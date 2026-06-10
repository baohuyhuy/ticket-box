## Context

TicketBox is a greenfield concert ticketing platform built for Vietnamese events that attract 80k+ concurrent users at sale open. The system must handle ticket inventory contention (200 SVIP seats, tens of thousands of buyers), protect payment integrity, allow offline gate check-in at stadiums with poor connectivity, and integrate a one-way CSV guest list pipeline with no callback API. The backend stack is Java 25 + Spring Boot 4 (Gradle Groovy DSL); frontend is React/Next.js; mobile checker app is React Native.

## Goals / Non-Goals

**Goals:**
- Handle 80,000 concurrent users at ticket sale open without data corruption or double-selling
- Enforce per-user ticket purchase limits atomically under concurrent load
- Process payments via VNPAY/MoMo with idempotency and circuit breaker protection
- Support offline QR check-in with conflict-free sync when connectivity resumes
- Expose role-restricted access across web, admin, and mobile surfaces
- Generate AI artist bios from uploaded PDF press kits
- Import nightly VIP guest CSV without interrupting live system
- Cache high-read concert pages to keep database read load manageable

**Non-Goals:**
- Real VNPAY/MoMo production credentials (sandbox/mock used in development)
- Horizontal auto-scaling / Kubernetes (Docker Compose only for this project)
- Full seat-by-seat seating (zone-level only: GA, SVIP, VIP, CAT1, CAT2)
- Real-time secondary ticket market or resale
- Multi-language i18n beyond Vietnamese/English

## Decisions

### D1 — Architecture: Modular Monolith with Domain Separation

**Decision:** Single Spring Boot application with clear module boundaries (concert, ticket, payment, checkin, notification, admin, ai-bio, csv-import), deployed as one service behind Nginx. Mobile checker app is a separate React Native client.

**Alternatives considered:**
- *Microservices*: Eliminates shared-process coupling but introduces distributed tracing, service mesh, and inter-service auth complexity that is disproportionate for an academic project.
- *Serverless functions*: Good for CSV import and AI bio, but complicates local Docker Compose dev and shared transaction management.

**Rationale:** Modular monolith gives domain isolation benefits of microservices while keeping operational complexity within Docker Compose. Module boundaries are enforced by package structure and tested integration boundaries, making a future split straightforward.

---

### D2 — Database: PostgreSQL as Primary + Redis as Cache/Lock Store

**Decision:** PostgreSQL for all persistent data (concerts, tickets, orders, users, check-ins, guest list). Redis for: cache-aside (concert data), rate limiting counters, idempotency key store, distributed locks.

**Alternatives considered:**
- *MongoDB*: Flexible schema useful for seat maps, but loses ACID transactions critical for ticket inventory atomicity.
- *MySQL*: Comparable to PostgreSQL; PostgreSQL chosen for `SELECT FOR UPDATE SKIP LOCKED` and better JSON support for SVG seat map metadata.

**Rationale:** Ticket purchase requires atomic decrement of inventory + order creation in one transaction — PostgreSQL ACID guarantees this. Redis handles all high-frequency low-latency operations (cache hits, rate limit buckets, lock acquisition) without touching PostgreSQL.

---

### D3 — Ticket Inventory Contention: Admission-Controlled Atomic Reservation

**Decision:** During sale-open spikes, buyers must first pass Redis-backed admission control before entering the purchase transaction. Admitted buyers receive a short-lived purchase token for a specific `(user_id, concert_id, ticket_type_id, quantity)`. The purchase API then performs a short PostgreSQL transaction that atomically reserves inventory and creates a `PENDING_PAYMENT` order. Payment gateway calls happen only after this transaction commits.

The inventory reservation SHOULD use a conditional PostgreSQL update rather than a long read-check-write transaction:

```sql
UPDATE ticket_type
SET remaining_quantity = remaining_quantity - :quantity
WHERE id = :ticketTypeId
  AND remaining_quantity >= :quantity;
```

If the update affects one row, reservation succeeded. If it affects zero rows, the ticket type is sold out or has insufficient inventory. The same transaction enforces the per-user limit and creates order/order-item records.

**Alternatives considered:**
- *Optimistic locking (version column)*: Lower contention in low-traffic scenarios, but at 80k concurrent users optimistic retry storms degrade throughput and UX.
- *Redis atomic decrement (DECR)*: Fast but requires a two-phase commit pattern to keep Redis and PostgreSQL consistent — adds complexity and failure modes.
- *Plain `SELECT FOR UPDATE` only*: Simple and correct, but exposes the hottest inventory row directly to 80k-user flash-sale traffic. Losing requests can wait on database locks only to learn that inventory is sold out.
- *Full queue-based reservation*: Fair and smooths traffic well, but adds asynchronous purchase UX, polling/SSE state, worker recovery, and more operational complexity than needed for this project.

**Rationale:** PostgreSQL remains the source of truth for inventory correctness, while Redis controls how many buyers reach the hot inventory row. This separates correctness from traffic shaping: PostgreSQL prevents oversell; admission control prevents connection-pool pressure, long lock queues, and retry storms. The inventory transaction is bounded to local database work only. Payment is handled later through the D6 state machine (`PENDING_PAYMENT`, `PAID`, `FAILED`, `PENDING_CONFIRMATION`, `EXPIRED`), and expired/failed payments release reservations idempotently.

---

### D4 — Per-User Purchase Limit: Redis Gate + PostgreSQL Counter Row

**Decision:** Redis `INCR`/`INCRBY` per `(user_id, concert_id, ticket_type_id)` key acts as the first cheap, TTL-bound gate; PostgreSQL acts as the hard guard through a per-user/per-ticket-type counter row updated conditionally inside the reservation transaction. Redis counters are compensated when the PostgreSQL reservation fails or a reservation is released; they never replace the PostgreSQL counter as the source of truth.

The PostgreSQL table stores at least `(user_id, ticket_type_id, paid_quantity, active_reserved_quantity)` with a unique key on `(user_id, ticket_type_id)`. The reservation transaction creates the counter row with zero quantities when it does not already exist, then increments `active_reserved_quantity` only when `paid_quantity + active_reserved_quantity + :quantity <= per_user_limit`; if that conditional update affects zero rows, the purchase is rejected. On payment success, the same counter row moves quantity from `active_reserved_quantity` to `paid_quantity`. On payment failure or expiry, it decrements `active_reserved_quantity` idempotently.

`PAID` orders count permanently toward the configured limit, while active `PENDING_PAYMENT` / `PENDING_CONFIRMATION` reservations count temporarily until they are paid, failed, or expired.

**Rationale:** Redis check rejects excess requests cheaply before they reach the DB transaction, while its TTL bounds stale prefilter state after crashes or retries. PostgreSQL is the source of truth and prevents any bypass via race conditions because concurrent requests for the same `(user_id, ticket_type_id)` serialize on the same counter row. Counting active reservations temporarily prevents a user from bypassing limits by opening many unpaid orders during a flash sale. Two-layer defense handles the "many concurrent requests from same user" scenario explicitly called out in the project requirements.

---

### D5 — Rate Limiting: Token Bucket in Redis (Lua Script)

**Decision:** Each API endpoint (especially `POST /tickets/purchase`) has a Token Bucket enforced by a Lua script executed atomically in Redis. Buckets are keyed by IP and by authenticated `user_id`. Exceeded requests receive `429 Too Many Requests` with `Retry-After`.

For high-demand ticket types, D3 admission control is applied in addition to generic rate limiting. Rate limiting blocks abusive request volume; admission control limits how many legitimate buyers enter the scarce-ticket reservation transaction.

**Alternatives considered:**
- *Fixed Window*: Simple but bursty at window boundary — a user can double the allowed rate by timing requests across the window edge.
- *Sliding Window Log*: Accurate but stores a timestamp per request — high memory cost at 80k users.
- *Leaky Bucket*: Smooths output but queues requests, adding latency under load.

**Rationale:** Token Bucket allows short bursts (natural user behavior) while capping sustained rate. Lua script atomicity in Redis means no race conditions between check and consume. Per-IP + per-user dual keying blocks both anonymous bots and authenticated multi-account abuse.

---

### D6 — Payment Reliability: Circuit Breaker (Resilience4j) + Idempotency Keys

**Decision:**
- *Circuit Breaker*: Resilience4j `@CircuitBreaker` wraps all VNPAY/MoMo calls. Thresholds: 5 failures in 10-second window → Open; 30s wait → Half-Open probe. When Open, purchase flow returns a user-facing "payment temporarily unavailable" with no charge.
- *Idempotency Key*: Client generates a UUID per purchase attempt and sends it as `Idempotency-Key` header. Backend stores `(key → result)` in Redis with 24h TTL. Duplicate requests within TTL return the cached result without re-charging.

**Alternatives considered:**
- *Retry with exponential backoff only*: Does not protect against gateway partial failures where the charge went through but the response was lost.
- *Saga pattern*: Correct for multi-service distributed transactions but overengineered for a monolith where the payment call is a single outbound HTTP call.

**Rationale:** Idempotency key prevents double-charge even when the client retries aggressively. Circuit Breaker prevents cascade failure where a slow gateway exhausts connection pool threads and brings down the whole API.

---

### D7 — Auth: JWT with Refresh Tokens, RBAC Middleware

**Decision:** Stateless JWT access tokens (15-min TTL) + refresh tokens stored in `refresh_tokens` table (7-day TTL, rotated on use). Roles encoded in JWT claims: `AUDIENCE`, `ORGANIZER`, `CHECKER`. Spring Security `@PreAuthorize` enforces roles at controller method level; a global filter rejects expired or tampered tokens.

**Alternatives considered:**
- *Session-based auth*: Requires sticky sessions or shared session store — adds Redis coupling for auth state.
- *API keys for Checker*: Simpler but doesn't support user identity for audit logs.

**Rationale:** JWT is stateless and scales horizontally. Short access token TTL limits blast radius of token theft. Refresh token rotation invalidates stolen refresh tokens on next legitimate use.

---

### D8 — QR E-Ticket: JWT-Signed Payload

**Decision:** E-ticket QR code encodes a JWT signed with an HMAC-SHA256 secret. Payload: `{ticket_id, order_id, user_id, concert_id, ticket_type, issued_at}`. Checker app verifies signature offline using the embedded public key bundle.

**Rationale:** JWT signature allows the checker app to validate authenticity without a network call. The `ticket_id` is then used for duplicate-entry detection (both online and in offline sync queue).

---

### D9 — Offline Check-in: Local SQLite + Sync Queue

**Decision:** React Native checker app stores scanned check-ins in local SQLite. On scan: write to local DB first, then attempt sync to backend. If offline: queue the record. On reconnect: flush queue to `POST /checkins/batch`. Backend applies check-ins with idempotent upsert on `ticket_id`; last-write-wins conflict policy with server timestamp authority.

**Alternatives considered:**
- *CRDTs*: Correct but significant implementation complexity for a check-in-only use case.
- *Reject if offline*: Unacceptable — project requirement explicitly requires offline operation.

**Rationale:** Check-in is append-only (a ticket is either checked-in or not). Last-write-wins is safe because duplicate check-ins are detected by `ticket_id` uniqueness constraint on backend. The one-way nature (ticket can only transition to checked-in, never back) eliminates merge conflicts.

**Implementation note — SQLite as universal scan log:** The local SQLite `checkins` table is not merely an offline buffer; it is the authoritative scan log for this device regardless of connectivity. All scans — online and offline — write to SQLite first before any backend call is made. This ensures that if the device transitions from online to offline mid-session, already-scanned tickets are still rejected locally without requiring a network check. Local records carry one of three statuses: `SYNCED` (backend confirmed), `PENDING_SYNC` (awaiting sync), or `CONFLICT` (backend rejected — already admitted by another device). All three statuses block re-entry on this device.

---

### D10 — Caching: Cache-Aside with Redis, Two-Tier TTL

**Decision:**
- Concert list: TTL 5 minutes. Invalidated on any concert create/update/cancel.
- Concert detail (incl. ticket type info): TTL 60 seconds. Invalidated on concert update.
- Ticket availability count: TTL 10 seconds + active invalidation after each inventory reservation and reservation release.
- No caching on purchase/checkout endpoints.

**Rationale:** Concert metadata changes rarely; 5-min stale list is acceptable. Ticket counts must be near-real-time (10s TTL) so buyers see accurate availability. Active invalidation on reservation and release ensures counts change promptly rather than waiting out the TTL.

---

### D11 — AI Artist Bio: Claude API with PDF Text Extraction

**Decision:** Organizer uploads PDF → backend extracts text via Apache PDFBox → sends to Claude API (`claude-sonnet-4-6`) with a structured prompt → stores generated bio in `concerts.artist_bio`. Processing is async (background Spring `@Async` task); UI shows "Generating..." until complete.

**Rationale:** PDFBox is Apache-licensed, embeds cleanly into Spring Boot, and handles multi-page press kit PDFs. Async processing avoids blocking the upload endpoint during AI call latency.

---

### D12 — VIP Guest CSV Import: Scheduled Job with Idempotent Upsert

**Decision:** Spring `@Scheduled` job runs nightly at 02:00 (configurable). Reads CSV from a watched directory (or S3 bucket mount). Parses rows with Jakarta CSV; skips malformed rows with a structured error log. Upserts into `vip_guests` table on `(concert_id, name, phone_normalized)` unique key — duplicates update instead of insert. Job runs in a separate transaction; failures do not affect live traffic.

**Rationale:** No brand sponsor API exists — CSV drop is the only integration point. Idempotent upsert means re-processing the same file is safe. Separate transaction isolation means a bad CSV file cannot corrupt existing guest data.

---

### D13 — Notification Architecture: Strategy Pattern for Channels

**Decision:** `NotificationService` dispatches through a list of registered `NotificationChannel` implementations (email via JavaMailSender, in-app via WebSocket/SSE). New channels (Zalo OA, SMS) added by implementing the interface and registering as a Spring bean — zero changes to call sites.

**Rationale:** Project requirement explicitly states the system must be extensible for new notification channels without major changes. Strategy pattern + Spring bean registration is the natural implementation in Spring Boot.

---

### D14 — Message Broker: Redis Pub/Sub for Notifications

**Decision:** Use Redis Pub/Sub for internal event dispatch (purchase-confirmed → notification workers). Not RabbitMQ/Kafka.

**Rationale:** Redis is already in the stack for cache and rate limiting. Redis Pub/Sub is sufficient for at-most-once notification delivery (losing a push notification is acceptable; losing a payment event is not — payment state is handled synchronously in the transaction). Avoids adding a 4th infrastructure service.

## Risks / Trade-offs

- **Inventory hot-row contention under extreme load** → 80k buyers can still concentrate on one scarce ticket type (e.g., 200 SVIP seats). Mitigation: Redis admission control limits how many buyers enter the purchase transaction; PostgreSQL performs only a short atomic reservation transaction; payment calls are outside the inventory transaction. Accept: inventory remains serialized at the source of truth, but excess buyers wait or fail before consuming database connections.

- **Redis single point of failure** → Cache miss degrades to DB load; generic rate limiting falls back to allow-all; gated purchase admission fails closed for scarce ticket types to protect inventory transactions. Mitigation: Redis persistence (AOF) enabled; accept degraded browsing performance during Redis restart, but do not allow uncontrolled flash-sale purchase traffic.

- **Offline check-in clock skew** → Mobile device time may differ from server time, affecting timestamp ordering. Mitigation: server timestamp is authoritative for `checked_in_at`; device timestamp is stored separately for audit only.

- **Payment confirmation uncertainty** → User was redirected to the gateway and may have paid, but the webhook or redirect callback is delayed or lost. Mitigation: idempotency key ensures retry returns the same order; webhook from VNPAY/MoMo reconciles async; order remains `PENDING_CONFIRMATION` until webhook success/failure or expiry. If payment URL creation times out before the user is redirected, the order is marked `FAILED` and the reservation is released instead.

- **PDF text extraction quality** → Scanned PDFs or image-only press kits yield no extractable text. Mitigation: validate extracted text length before calling Claude API; surface error to Organizer with "Text extraction failed — please upload a text-based PDF."

- **CSV malformed data** → Sponsor sends inconsistent column names or encoding. Mitigation: flexible header mapping (case-insensitive, trim whitespace); log and skip individual bad rows; alert Organizer via admin dashboard after import.

---

### D15 — Runtime & Build Stack: Java 25 + Spring Boot 4 + Gradle (Groovy DSL)

**Decision:** Backend targets Java 25 and Spring Boot 4. Build system is Gradle with the Groovy DSL (`build.gradle`).

**Alternatives considered:**
- *Java 21 LTS + Spring Boot 3*: The previous LTS pairing; more library ecosystem coverage but misses Java 25 virtual thread improvements and newer language features.
- *Maven*: Wider familiarity in enterprise Java, but more verbose; Gradle offers shorter build scripts and better incremental compilation performance.
- *Gradle Kotlin DSL*: Statically typed, IDE-friendly, but team preference is Groovy DSL for this project.

**Rationale:**
- Java 25 brings finalized virtual threads (Project Loom), enabling high-concurrency ticket purchase handling without managing thread pools manually — directly relevant to the 80k concurrent user requirement.
- Spring Boot 4 (built on Spring Framework 7) aligns with Jakarta EE 11 and provides first-class virtual thread support via `spring.threads.virtual.enabled=true`.
- Gradle Groovy DSL is familiar, concise, and well-supported by the Spring Boot Gradle plugin.

**Compatibility notes:**
- Verify all third-party dependencies (Resilience4j, Apache PDFBox, jjwt, Jakarta CSV) against the Spring Boot 4 BOM before locking versions.
- Spring Boot 4 requires Java 17 minimum; Java 25 is forward-compatible.
- Spring Security 7 (bundled with SB4) changes some configuration APIs — security config must use the lambda DSL, not deprecated `WebSecurityConfigurerAdapter`.
