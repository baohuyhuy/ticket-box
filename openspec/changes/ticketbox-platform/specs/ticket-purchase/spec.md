## ADDED Requirements

### Requirement: Authenticated user can purchase tickets
An authenticated AUDIENCE user SHALL be able to select a ticket type and quantity, proceed to payment, and receive a QR e-ticket upon successful payment.

#### Scenario: Successful purchase end-to-end
- **WHEN** an authenticated user selects 2 CAT1 tickets, completes payment via VNPAY, and the gateway confirms payment
- **THEN** the system reserves ticket inventory by 2, creates an order that transitions from PENDING_PAYMENT to PAID, and issues 2 QR e-tickets to the user

#### Scenario: Purchase attempt before sale opens
- **WHEN** a user attempts to purchase tickets before the ticket type's sale open datetime
- **THEN** the system returns HTTP 403 with message "Sale has not opened yet"

#### Scenario: Purchase attempt for sold-out ticket type
- **WHEN** a user attempts to purchase tickets for a ticket type with zero remaining inventory
- **THEN** the system returns HTTP 409 with message "Tickets sold out" without initiating a payment session

### Requirement: Purchase requests require admission during sale-open spikes
The system SHALL protect scarce ticket types from flash-sale overload by requiring admitted buyers to present a short-lived purchase token before executing the inventory reservation transaction.

#### Scenario: Buyer admitted to purchase
- **WHEN** a buyer passes Redis-backed admission control for a specific ticket type and quantity
- **THEN** the system issues a short-lived purchase token bound to the user, concert, ticket type, quantity, and expiry time

#### Scenario: Purchase request without valid admission token during active sale gate
- **WHEN** a buyer submits a purchase request for a gated ticket type without a valid purchase token
- **THEN** the system rejects the request before database inventory reservation and returns HTTP 429 or HTTP 403 with a retry/wait instruction

#### Scenario: Admission stops after ticket type sells out
- **WHEN** the system determines that a ticket type is sold out or no longer has enough reservable inventory
- **THEN** the system stops issuing new purchase tokens for that ticket type and returns sold-out feedback without sending buyers into the purchase transaction

### Requirement: Per-user ticket purchase limit is enforced atomically
The system SHALL prevent any user from purchasing or actively reserving more tickets of a given ticket type than the configured per-user limit, even when submitting multiple concurrent requests.

The hard guard SHALL be a PostgreSQL per-user/per-ticket-type counter row, not an aggregate count over orders. During reservation, the system SHALL atomically increment `active_reserved_quantity` only when `paid_quantity + active_reserved_quantity + requested_quantity <= per_user_limit`.

#### Scenario: User within purchase limit
- **WHEN** a user purchases 1 SVIP ticket (limit is 2) and then attempts to purchase 1 more SVIP ticket
- **THEN** the second purchase succeeds; total owned SVIP tickets is 2

#### Scenario: User at purchase limit
- **WHEN** a user already owns 2 SVIP tickets (limit is 2) and attempts to purchase 1 more
- **THEN** the system returns HTTP 409 with message "Purchase limit reached for this ticket type"

#### Scenario: Concurrent requests bypassing limit
- **WHEN** a user submits 3 simultaneous purchase requests for SVIP tickets (limit is 2)
- **THEN** at most 2 requests succeed; all others are rejected with HTTP 409; total owned never exceeds 2

#### Scenario: Counter row serializes concurrent limit checks
- **WHEN** multiple purchase transactions for the same user and ticket type attempt to reserve inventory at the same time
- **THEN** they contend on the same PostgreSQL counter row and only transactions whose conditional counter update succeeds may proceed to inventory reservation

#### Scenario: Pending reservations count temporarily toward limit
- **WHEN** a user has 2 SVIP tickets in active PENDING_PAYMENT or PENDING_CONFIRMATION orders and the SVIP limit is 2
- **THEN** another SVIP purchase request is rejected until one pending reservation becomes PAID, FAILED, or EXPIRED

#### Scenario: Reservation state updates per-user counter
- **WHEN** a reserved order transitions to PAID
- **THEN** the system idempotently moves the order quantity from active reserved count to paid count for the user and ticket type
- **WHEN** a reserved order transitions to FAILED or EXPIRED
- **THEN** the system idempotently removes the order quantity from active reserved count without increasing paid count

### Requirement: Ticket inventory is reserved atomically
The system SHALL ensure that concurrent reservations of the same ticket type never result in negative inventory or two users holding the same last ticket.

#### Scenario: Last ticket purchased by one buyer
- **WHEN** two users simultaneously attempt to purchase the last remaining SVIP ticket
- **THEN** exactly one inventory reservation succeeds and the other receives HTTP 409 "Tickets sold out"

#### Scenario: Reservation transaction is bounded to database work
- **WHEN** a buyer submits a valid purchase request
- **THEN** the system atomically reserves inventory, enforces the per-user limit, and creates a PENDING_PAYMENT order in one PostgreSQL transaction
- **AND** the system does not call VNPAY, MoMo, email, notification, or any other external service while the inventory transaction is open

#### Scenario: Failed or expired payment releases reservation
- **WHEN** a PENDING_PAYMENT order fails payment or expires before payment confirmation
- **THEN** the system idempotently releases the reserved inventory and marks the order FAILED or EXPIRED

### Requirement: User receives QR e-ticket after successful payment
After a payment is confirmed, the system SHALL generate a unique, cryptographically-signed QR code for each purchased ticket and deliver it to the buyer.

#### Scenario: E-ticket delivered after payment confirmation
- **WHEN** payment is confirmed by the gateway webhook or redirect callback
- **THEN** the system generates a JWT-signed QR code per ticket, stores it in the order, and sends it to the user via the notification system within 30 seconds

#### Scenario: QR code is unique per ticket
- **WHEN** two users purchase tickets for the same concert
- **THEN** each ticket has a distinct QR code that cannot be used to check in another ticket

### Requirement: Unauthenticated users cannot purchase tickets
The system SHALL reject purchase attempts from unauthenticated requests.

#### Scenario: Purchase without authentication
- **WHEN** an unauthenticated user attempts to POST to the purchase endpoint
- **THEN** the system returns HTTP 401 and does not create any order or payment session
