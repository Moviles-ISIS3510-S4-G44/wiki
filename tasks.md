# MarketplaceAndes — GitHub Issues Backlog (Complete, 30+)

Source diagrams:
- `detail.mmd` (feature architecture and flows)
- `uml.mmd` (domain entities/enums)

> Each issue includes: **Title, Description, Tasks, Definition of Done**, plus useful metadata fields.

---

## Issue 01 — Auth: Login endpoint with JWT access/refresh
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, auth, security
- **Epic:** Authentication
- **Dependencies:** None
- **Estimate:** M
- **Description:** Implement `POST /auth/login` using `AuthController` + `AuthService` + `JWTService`.
- **Tasks:**
  - [ ] Define login request/response schemas
  - [ ] Validate credentials against `UserRepository`
  - [ ] Issue access + refresh JWT with claims
  - [ ] Return secure token payload and expiry info
  - [ ] Add tests for success/failure credentials
- **Definition of Done:**
  - Login returns valid access/refresh tokens
  - Invalid credentials return expected auth error
  - Unit + integration tests pass

## Issue 02 — Auth: Refresh token endpoint and rotation
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, auth, security
- **Epic:** Authentication
- **Dependencies:** Issue 01
- **Estimate:** M
- **Description:** Implement `POST /auth/refresh` with refresh-token verification and rotation.
- **Tasks:**
  - [ ] Implement refresh endpoint contract
  - [ ] Verify token validity and expiration
  - [ ] Rotate refresh token and re-issue access token
  - [ ] Add invalid/revoked token handling
  - [ ] Add tests for replay and expired tokens
- **Definition of Done:**
  - Refresh path safely rotates tokens
  - Replayed/expired token attempts are rejected
  - Tests cover rotation + error paths

## Issue 03 — Auth: Bearer JWT validation middleware/dependency
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, auth
- **Epic:** Authentication
- **Dependencies:** Issue 01
- **Estimate:** S
- **Description:** Add reusable bearer token validation for protected routes.
- **Tasks:**
  - [ ] Implement JWT verification dependency
  - [ ] Inject current user claims into request context
  - [ ] Enforce on non-public routes
  - [ ] Standardize auth error responses
- **Definition of Done:**
  - Protected routes require valid bearer token
  - Claims are available to controllers/services
  - Unauthorized requests fail consistently

## Issue 04 — Auth: User profile endpoint (`getCurrentUserProfile`)
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, auth, user
- **Epic:** Authentication
- **Dependencies:** Issue 03
- **Estimate:** S
- **Description:** Implement authenticated endpoint for current user profile.
- **Tasks:**
  - [ ] Add `/auth/me` route
  - [ ] Fetch user by claim subject (`userId`)
  - [ ] Return profile DTO with `UserStatus`
  - [ ] Add integration test with bearer auth
- **Definition of Done:**
  - Authenticated users can retrieve own profile
  - Response shape is documented and stable

## Issue 05 — Auth: Token claims and session policy hardening
- **Type:** Improvement
- **Priority:** P1
- **Labels:** security, auth
- **Epic:** Authentication
- **Dependencies:** Issues 01, 02
- **Estimate:** M
- **Description:** Harden token claims (`iss`, `aud`, `iat`, `exp`, `sub`, `jti`) and session policy.
- **Tasks:**
  - [ ] Define mandatory claims schema
  - [ ] Validate issuer/audience in verifier
  - [ ] Enforce TTL policy per token type
  - [ ] Document security defaults
- **Definition of Done:**
  - Tokens contain and validate required claims
  - Security policy documented and tested

## Issue 06 — Listings: Create listing endpoint
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, listings
- **Epic:** Listings
- **Dependencies:** Issues 03, 11
- **Estimate:** M
- **Description:** Implement listing creation path from controller to repository.
- **Tasks:**
  - [ ] Define listing create DTO
  - [ ] Validate required fields and enum values
  - [ ] Persist listing in `ItemRepository.create`
  - [ ] Return created listing resource
- **Definition of Done:**
  - Authenticated eligible sellers can create listings
  - Listing persists with consistent schema

## Issue 07 — Listings: Update listing endpoint
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, listings
- **Epic:** Listings
- **Dependencies:** Issue 06
- **Estimate:** M
- **Description:** Implement update listing by owner with partial update support.
- **Tasks:**
  - [ ] Add update endpoint and DTO
  - [ ] Validate ownership/authorization
  - [ ] Persist changes via `ItemRepository.update`
  - [ ] Add tests for owner vs non-owner
- **Definition of Done:**
  - Only owner can update listing
  - Updated fields persist and are returned correctly

## Issue 08 — Listings: Marketplace list/search endpoint
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, listings, search
- **Epic:** Listings
- **Dependencies:** Issue 06
- **Estimate:** M
- **Description:** Implement `listMarketplaceItems(filters)` with pagination/filtering.
- **Tasks:**
  - [ ] Support category, condition, price range filters
  - [ ] Add pagination and sort options
  - [ ] Implement `ItemRepository.search`
  - [ ] Add query parameter validation
- **Definition of Done:**
  - Filtered/paginated search returns expected data
  - Query performance and response contract validated

## Issue 09 — Listings: Seller verification checks before publish
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, listings, trust
- **Epic:** Listings
- **Dependencies:** Issue 03
- **Estimate:** M
- **Description:** Enforce `SellerVerificationService` gate before listing publish.
- **Tasks:**
  - [ ] Implement `runSellerChecks` and `isEligibleSeller`
  - [ ] Integrate check into listing publish flow
  - [ ] Return actionable reason codes when blocked
  - [ ] Add tests for each verification status
- **Definition of Done:**
  - Ineligible sellers cannot publish listings
  - Eligibility outcomes are deterministic and tested

## Issue 10 — Listings: Delivery methods and item condition validation
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, listings, validation
- **Epic:** Listings
- **Dependencies:** Issues 06, 31
- **Estimate:** S
- **Description:** Validate `DeliveryMethod` and `ItemCondition` enum inputs from API.
- **Tasks:**
  - [ ] Centralize enum value validation
  - [ ] Add request model constraints
  - [ ] Add invalid enum tests
- **Definition of Done:**
  - Invalid enum values are rejected with clear errors
  - Valid values map consistently to domain model

## Issue 11 — Domain: User status enum implementation (`UserStatus`)
- **Type:** Feature
- **Priority:** P1
- **Labels:** domain, backend
- **Epic:** Domain Modeling
- **Dependencies:** None
- **Estimate:** S
- **Description:** Implement canonical `UserStatus` enum from UML.
- **Tasks:**
  - [ ] Add enum: FACULTY_STUDENT, PROFESSOR, ALUMNI, EXTERNAL
  - [ ] Wire enum into User model/DTOs
  - [ ] Add serialization tests
- **Definition of Done:**
  - Enum is used consistently across API/domain layers

## Issue 12 — Purchases: Create purchase orchestration endpoint
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, purchase
- **Epic:** Purchase Flow
- **Dependencies:** Issues 03, 08, 13, 14
- **Estimate:** L
- **Description:** Implement `createPurchase(itemId, buyerId)` orchestration.
- **Tasks:**
  - [ ] Build endpoint and command DTO
  - [ ] Check availability in `InventoryService`
  - [ ] Reserve stock
  - [ ] Authorize payment
  - [ ] Persist purchase in `PurchaseRepository`
  - [ ] Confirm purchase status
- **Definition of Done:**
  - End-to-end purchase succeeds for valid scenarios
  - Status transitions are persisted correctly

## Issue 13 — Purchases: Inventory availability + reservation service
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, purchase, inventory
- **Epic:** Purchase Flow
- **Dependencies:** Issue 06
- **Estimate:** M
- **Description:** Implement inventory operations used by purchase flow.
- **Tasks:**
  - [ ] Implement `checkAvailability`
  - [ ] Implement `reserveStock`
  - [ ] Implement `releaseStock`
  - [ ] Add concurrency-safe stock handling
- **Definition of Done:**
  - Stock cannot go negative under concurrent requests
  - Reserve/release behavior is tested

## Issue 14 — Purchases: Payment service abstraction (authorize/capture/refund)
- **Type:** Feature
- **Priority:** P0
- **Labels:** backend, payment
- **Epic:** Purchase Flow
- **Dependencies:** None
- **Estimate:** M
- **Description:** Implement payment service interface and mock/provider adapter.
- **Tasks:**
  - [ ] Define authorize/capture/refund contracts
  - [ ] Implement provider adapter abstraction
  - [ ] Add idempotency keys for payment operations
  - [ ] Add failure simulation tests
- **Definition of Done:**
  - Payment operations are abstracted and testable
  - Failure paths are handled without data corruption

## Issue 15 — Purchases: Cancel purchase endpoint with compensation
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, purchase
- **Epic:** Purchase Flow
- **Dependencies:** Issues 12, 13, 14
- **Estimate:** M
- **Description:** Implement cancellation flow with stock release and refund rules.
- **Tasks:**
  - [ ] Add cancel endpoint + validation
  - [ ] Define cancellable status matrix
  - [ ] Trigger refund when already captured
  - [ ] Release reserved stock
  - [ ] Update status in repository
- **Definition of Done:**
  - Cancel follows business rules and compensations
  - Final status + side effects are consistent

## Issue 16 — Purchases: Track purchase endpoint
- **Type:** Feature
- **Priority:** P2
- **Labels:** backend, purchase
- **Epic:** Purchase Flow
- **Dependencies:** Issue 12
- **Estimate:** S
- **Description:** Implement status retrieval endpoint for purchases.
- **Tasks:**
  - [ ] Add tracking endpoint
  - [ ] Query purchase by ID + owner checks
  - [ ] Return timeline/status details
- **Definition of Done:**
  - Buyer can track purchase status reliably

## Issue 17 — Purchases: Transactional consistency and rollback policy
- **Type:** Improvement
- **Priority:** P0
- **Labels:** backend, purchase, reliability
- **Epic:** Purchase Flow
- **Dependencies:** Issues 12, 13, 14
- **Estimate:** M
- **Description:** Define and implement rollback guarantees across inventory/payment/persistence.
- **Tasks:**
  - [ ] Add transaction boundary strategy
  - [ ] Implement compensating actions on partial failure
  - [ ] Add integration tests for mid-flow failures
- **Definition of Done:**
  - Partial failures do not leave inconsistent purchase state

## Issue 18 — Chat: Create thread endpoint
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, chat
- **Epic:** Chat
- **Dependencies:** Issue 03
- **Estimate:** M
- **Description:** Implement `createThread(buyerId, sellerId, itemId)` with participant validation.
- **Tasks:**
  - [ ] Add endpoint and DTO
  - [ ] Validate participants and item context
  - [ ] Persist thread in `MessageRepository.createThread`
  - [ ] Prevent duplicate active threads per item pair (rule-based)
- **Definition of Done:**
  - Thread creation works with valid participants
  - Duplicate thread behavior follows defined rule

## Issue 19 — Chat: Send message endpoint
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, chat
- **Epic:** Chat
- **Dependencies:** Issue 18
- **Estimate:** M
- **Description:** Implement message send path with authorization and persistence.
- **Tasks:**
  - [ ] Add send message endpoint
  - [ ] Verify sender belongs to thread
  - [ ] Persist message via repository
  - [ ] Return server message metadata (id, timestamp)
- **Definition of Done:**
  - Authorized participants can send messages
  - Message data persists and is queryable

## Issue 20 — Chat: List threads endpoint per user
- **Type:** Feature
- **Priority:** P2
- **Labels:** backend, chat
- **Epic:** Chat
- **Dependencies:** Issue 18
- **Estimate:** S
- **Description:** Implement thread listing for authenticated users.
- **Tasks:**
  - [ ] Add list threads endpoint
  - [ ] Include last message summary + timestamps
  - [ ] Add pagination support
- **Definition of Done:**
  - Users retrieve only their own threads
  - Pagination works and is tested

## Issue 21 — Chat: Get thread messages endpoint
- **Type:** Feature
- **Priority:** P2
- **Labels:** backend, chat
- **Epic:** Chat
- **Dependencies:** Issues 18, 19
- **Estimate:** S
- **Description:** Implement paginated message retrieval for a thread.
- **Tasks:**
  - [ ] Add endpoint for thread message history
  - [ ] Enforce participant access control
  - [ ] Support cursor/offset pagination
- **Definition of Done:**
  - Message history is ordered and access-controlled

## Issue 22 — Analytics: Event ingestion endpoint (`/analytics/events`)
- **Type:** Feature
- **Priority:** P1
- **Labels:** backend, analytics
- **Epic:** Analytics Pipeline
- **Dependencies:** Issue 03
- **Estimate:** M
- **Description:** Implement analytics event API for receiving app events.
- **Tasks:**
  - [ ] Add batch ingestion route
  - [ ] Parse request list and validate payload shape
  - [ ] Return accepted/rejected counters
  - [ ] Add contract tests
- **Definition of Done:**
  - Valid events are accepted in batch
  - Response includes clear ingestion summary

## Issue 23 — Analytics: Event schema validation and versioning
- **Type:** Feature
- **Priority:** P1
- **Labels:** analytics, validation
- **Epic:** Analytics Pipeline
- **Dependencies:** Issue 22
- **Estimate:** M
- **Description:** Implement strict schema validation and `schemaVersion` policy.
- **Tasks:**
  - [ ] Define event schema model
  - [ ] Validate required attributes and types
  - [ ] Reject unsupported schema versions
  - [ ] Add forward-compatibility notes in docs
- **Definition of Done:**
  - Invalid schema payloads are rejected deterministically
  - Supported schema versions are documented

## Issue 24 — Analytics: Event normalization and enrichment pipeline
- **Type:** Feature
- **Priority:** P1
- **Labels:** analytics, pipeline
- **Epic:** Analytics Pipeline
- **Dependencies:** Issue 23
- **Estimate:** M
- **Description:** Implement `normalize` + `enrichWithUserStats` stages.
- **Tasks:**
  - [ ] Normalize event names/properties
  - [ ] Add enrichment from user/seller context
  - [ ] Guarantee deterministic transformed output
  - [ ] Add unit tests for transformation rules
- **Definition of Done:**
  - Pipeline emits normalized, enriched event records
  - Transform rules are covered by tests

## Issue 25 — Analytics: Batch and flush strategy
- **Type:** Feature
- **Priority:** P1
- **Labels:** analytics, pipeline
- **Epic:** Analytics Pipeline
- **Dependencies:** Issue 24
- **Estimate:** M
- **Description:** Implement event buffering and flush triggers for storage.
- **Tasks:**
  - [ ] Implement batch size threshold
  - [ ] Implement flush interval threshold
  - [ ] Add retry/backoff for flush failures
  - [ ] Add metrics for queue depth and flush latency
- **Definition of Done:**
  - Batching/flush behavior is predictable and observable
  - Failed flushes recover without silent loss

## Issue 26 — Analytics: Write partitioned Parquet files
- **Type:** Feature
- **Priority:** P1
- **Labels:** analytics, parquet, storage
- **Epic:** Analytics Pipeline
- **Dependencies:** Issue 25
- **Estimate:** M
- **Description:** Persist events to partitioned Parquet lake (`dt`, `hour`).
- **Tasks:**
  - [ ] Implement `writePartitioned(events)`
  - [ ] Define partition naming conventions
  - [ ] Validate schema consistency on write
  - [ ] Add local filesystem test setup
- **Definition of Done:**
  - Events are written to partitioned Parquet paths
  - Output is queryable by date/hour partition

## Issue 27 — Analytics: DuckDB query service
- **Type:** Feature
- **Priority:** P2
- **Labels:** analytics, duckdb
- **Epic:** Analytics Querying
- **Dependencies:** Issue 26
- **Estimate:** M
- **Description:** Implement `DuckDBEngine.queryEvents(sql)` against Parquet.
- **Tasks:**
  - [ ] Add query execution wrapper
  - [ ] Restrict/validate allowed query operations
  - [ ] Add performance smoke tests on sample partitions
- **Definition of Done:**
  - DuckDB can query Parquet partitions through service API

## Issue 28 — Analytics: Materialize seller metrics
- **Type:** Feature
- **Priority:** P2
- **Labels:** analytics, reporting
- **Epic:** Analytics Querying
- **Dependencies:** Issue 27
- **Estimate:** M
- **Description:** Implement `buildSellerMetrics()` aggregations.
- **Tasks:**
  - [ ] Define metric SQL (views/CTEs)
  - [ ] Build output schema for seller metrics
  - [ ] Add fixture-based correctness tests
- **Definition of Done:**
  - Seller metric outputs are reproducible and validated

## Issue 29 — Analytics: Materialize app usage metrics
- **Type:** Feature
- **Priority:** P2
- **Labels:** analytics, reporting
- **Epic:** Analytics Querying
- **Dependencies:** Issue 27
- **Estimate:** M
- **Description:** Implement `buildAppUsageMetrics()` from Parquet events.
- **Tasks:**
  - [ ] Define DAU/session/path metrics SQL
  - [ ] Build aggregation outputs and retention windows
  - [ ] Add fixture tests for expected values
- **Definition of Done:**
  - App usage metrics are generated and validated

## Issue 30 — API Quality: Bruno collection for all endpoint groups
- **Type:** Feature
- **Priority:** P2
- **Labels:** qa, api, tooling
- **Epic:** Developer Experience
- **Dependencies:** Issues 01, 06, 12, 18, 22
- **Estimate:** S
- **Description:** Create Bruno collection covering auth/items/purchases/chat/analytics.
- **Tasks:**
  - [ ] Add request definitions and examples
  - [ ] Add env variables for base URL and tokens
  - [ ] Add smoke flow scripts/order
- **Definition of Done:**
  - QA/dev can execute all critical APIs via Bruno collection

## Issue 31 — Domain: Implement `ItemCondition` enum canonicalization
- **Type:** Tech Debt
- **Priority:** P2
- **Labels:** domain, backend
- **Epic:** Domain Modeling
- **Dependencies:** None
- **Estimate:** S
- **Description:** Canonical enum support for NEW/AS_NEW/OLD across API and persistence.
- **Tasks:**
  - [ ] Define enum in domain layer
  - [ ] Map enum in API schemas
  - [ ] Add validation and serialization tests
- **Definition of Done:**
  - Enum is consistent in all layers and test-covered

## Issue 32 — Domain: Implement `DeliveryMethod` enum canonicalization
- **Type:** Tech Debt
- **Priority:** P2
- **Labels:** domain, backend
- **Epic:** Domain Modeling
- **Dependencies:** None
- **Estimate:** S
- **Description:** Canonical enum support for PICKUP/SHIPPING/MEETUP/DIGITAL_DELIVERY.
- **Tasks:**
  - [ ] Define enum in domain + DTOs
  - [ ] Validate user payload values
  - [ ] Add compatibility tests
- **Definition of Done:**
  - Delivery methods are validated and consistent system-wide

## Issue 33 — Data Access: Repository contracts and adapters alignment
- **Type:** Improvement
- **Priority:** P1
- **Labels:** backend, architecture
- **Epic:** Architecture Consistency
- **Dependencies:** Issues 06, 12, 18, 22
- **Estimate:** M
- **Description:** Standardize repository interfaces (`User`, `Item`, `Purchase`, `Message`).
- **Tasks:**
  - [ ] Define repository contracts and error model
  - [ ] Align adapter implementations
  - [ ] Add contract tests for each repository
- **Definition of Done:**
  - Repositories follow consistent contracts and behavior

## Issue 34 — Observability: Structured logging and correlation IDs
- **Type:** Improvement
- **Priority:** P1
- **Labels:** observability, sre, backend
- **Epic:** Operations
- **Dependencies:** Issues 01, 06, 12, 18, 22
- **Estimate:** M
- **Description:** Add request correlation IDs and structured logs across controllers/services.
- **Tasks:**
  - [ ] Add middleware for correlation ID
  - [ ] Include correlation ID in logs
  - [ ] Standardize log fields per module
  - [ ] Add redaction for sensitive payload fields
- **Definition of Done:**
  - Critical requests are traceable end-to-end via logs

## Issue 35 — Observability: Metrics and SLOs for critical flows
- **Type:** Improvement
- **Priority:** P2
- **Labels:** observability, metrics
- **Epic:** Operations
- **Dependencies:** Issue 34
- **Estimate:** M
- **Description:** Add latency/error/success metrics for auth/listing/purchase/chat/analytics.
- **Tasks:**
  - [ ] Define metrics per endpoint group
  - [ ] Expose metrics endpoint/exporter
  - [ ] Define initial SLO thresholds and alerts
- **Definition of Done:**
  - Dashboards and alert baselines exist for critical flows

## Issue 36 — Documentation: Architecture-to-code mapping and runbooks
- **Type:** Documentation
- **Priority:** P3
- **Labels:** docs, architecture
- **Epic:** Documentation
- **Dependencies:** Issues 01-35
- **Estimate:** M
- **Description:** Document mapping from diagram components/flows to concrete modules and runbooks.
- **Tasks:**
  - [ ] Map each diagram class to code package/module
  - [ ] Document sequence for Auth/Listing/Purchase/Chat/Analytics
  - [ ] Add onboarding + operational runbook sections
- **Definition of Done:**
  - New contributors can implement and operate flows using docs only

---

## Suggested Milestones
- **M1 (Core MVP):** Issues 01, 02, 03, 06, 08, 09, 12, 13, 14, 18, 19, 22, 23
- **M2 (Reliability & Data):** Issues 15, 16, 17, 20, 21, 24, 25, 26, 27
- **M3 (Insights & Operations):** Issues 28, 29, 30, 33, 34, 35, 36, 04, 05, 10, 11, 31, 32
