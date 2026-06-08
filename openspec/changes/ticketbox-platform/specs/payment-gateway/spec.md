## ADDED Requirements

### Requirement: Payment is initiated via VNPAY or MoMo
The system SHALL support initiating a payment session through either VNPAY or MoMo based on the user's selection.

#### Scenario: VNPAY payment session created
- **WHEN** a user selects VNPAY and submits a purchase request
- **THEN** the system creates a pending order, calls the VNPAY API to create a payment URL, and returns the redirect URL to the client within 2 seconds

#### Scenario: MoMo payment session created
- **WHEN** a user selects MoMo and submits a purchase request
- **THEN** the system creates a pending order, calls the MoMo API to create a payment URL, and returns the redirect URL to the client within 2 seconds

### Requirement: Payment result is confirmed synchronously (Mock Gateway)
For the scope of the project, the system SHALL process the payment synchronously. The gateway acts as a mocked service returning an immediate success or failure response.

#### Scenario: Successful synchronous payment
- **WHEN** the backend calls the mock payment gateway and receives a success response
- **THEN** the system marks the order as PAID, and triggers e-ticket generation and notification

#### Scenario: Failed synchronous payment
- **WHEN** the backend calls the mock payment gateway and receives a failure response
- **THEN** the system marks the order as FAILED, releases the inventory reservation, and the user is informed of the failure

### Requirement: Each purchase attempt is idempotent
The system SHALL prevent a user from being charged twice for the same purchase attempt, regardless of client retries or network interruptions.

#### Scenario: Duplicate purchase request within TTL (DB Validated)
- **WHEN** a client sends a purchase request with the same Idempotency-Key header within 24 hours
- **THEN** the system checks Redis for the cached result. Before returning success, it verifies the order actually exists in the PostgreSQL database. If verified, it returns the cached result without initiating a new payment session. If the DB record is missing (due to a previous transaction rollback), it ignores the cache and returns an error.

#### Scenario: New purchase after TTL expiry
- **WHEN** a client sends a purchase request with an Idempotency-Key that expired more than 24 hours ago
- **THEN** the system treats it as a new request and creates a new payment session

#### Scenario: Purchase without idempotency key
- **WHEN** a client submits a purchase request without the Idempotency-Key header
- **THEN** the system generates and assigns an idempotency key server-side, and includes it in the response headers

### Requirement: Circuit breaker, Bulkhead, and Timeouts protect against gateway failures
The system SHALL use a circuit breaker, bulkhead, and strict timeouts to prevent cascading failures when VNPAY or MoMo is consistently unavailable or extremely slow.

#### Scenario: Bulkhead prevents thread pool exhaustion
- **WHEN** a sudden spike causes more than 20 concurrent payment creation calls to VNPAY/MoMo
- **THEN** the `@Bulkhead` immediately rejects the 21st request with HTTP 503 without waiting, protecting server thread pools

#### Scenario: Circuit breaker opens after threshold failures or timeouts
- **WHEN** 5 or more payment gateway calls fail or exceed the 3-second `@Timeout` limit within a 10-second window
- **THEN** the circuit breaker transitions to OPEN state and subsequent purchase attempts receive HTTP 503 "Payment temporarily unavailable" without attempting to call the gateway

#### Scenario: Circuit breaker probes gateway after cooldown
- **WHEN** the circuit breaker has been OPEN for 30 seconds
- **THEN** it transitions to HALF-OPEN and allows a single probe request; if the probe succeeds, it transitions to CLOSED

#### Scenario: Non-payment features available when circuit is open
- **WHEN** the payment circuit breaker is OPEN
- **THEN** concert browsing, ticket availability queries, check-in, and admin functions continue to operate normally

### Requirement: Payment timeout is handled synchronously
The system SHALL treat a timeout during the payment API call as a strict failure, assuming the synchronous mock gateway did not process the charge.

#### Scenario: Payment API times out
- **WHEN** the backend call to the gateway does not respond within the strict `@Timeout` limit (e.g., 3 seconds)
- **THEN** the system marks the order as FAILED, restores inventory (remaining += quantity), and returns HTTP 503 to the client. The user must start a new purchase attempt
