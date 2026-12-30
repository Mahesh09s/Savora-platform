# SAVORA — Architecture Decisions (ADR Summary)

---

## ADR-001: Modular Monolith Backend Over Microservices
- **Decision:** Build `backend/` as a single Spring Boot 4 modular monolith (`auth`, `user`, `catalog`, `engagement`, `booking`, `owner`, `admin`, `integration`).
- **Reason:** Eliminates distributed transactions and multi-repo overhead while keeping domain modules cleanly separable.
- **Trade-off:** Shared JVM and MySQL instance; mitigated by strict service interfaces and stateless horizontal scaling.

## ADR-002: Monorepo (`savora-platform`) & Single Canonical Flyway Path
- **Decision:** House `android/`, `web/`, `backend/`, `database/`, and `docs/` in one repository, with `backend/src/main/resources/db/migration/` as the single canonical Flyway migration folder (`database/` holds dev seeds & DBA scripts).
- **Reason:** Prevents schema drift between duplicate migration directories and keeps API contracts synchronized across Android, Web, and Backend.

## ADR-003: Java 17 LTS + Spring Boot 4.0.x (Verified Stack)
- **Decision:** Lock Java 17 LTS for both `backend/` and `android/` (preserving legacy `Foody` on JDK 8 untouched), and target **Spring Boot 4.0.x** with **SpringDoc OpenAPI `3.3.0`** and filter-wired **`bucket4j-core`**.
- **Reason:** Spring Boot 3.5.x OSS support ended June 30, 2026. Spring Boot 4.0.x retains Java 17 LTS compatibility, provides active OSS security patches, and works cleanly with SpringDoc 3.3.0 (built for Spring Boot 4 + Jackson 3) and Spring Boot-managed Flyway.
- **Trade-off:** `bucket4j-spring-boot-starter` is avoided in favor of `bucket4j-core` in a standard `OncePerRequestFilter` to prevent starter auto-configuration mismatches.

## ADR-004: Web Refresh Token in `HttpOnly` Cookie + Dev/Prod Proxy & CSRF Guards
- **Decision:** Store Web refresh tokens only in `HttpOnly; SameSite=Lax; Path=/api/v1/auth` cookies (`Secure=true` in prod, `Secure=false` in local HTTP `dev` profile via `savora.auth.cookie-secure`), with Vite `server.proxy` in dev and Vercel `/api/*` rewrite or shared custom domain in prod.
- **Reason:** Protects refresh tokens from XSS (`localStorage`/`sessionStorage` never used) while remaining testable over local HTTP.
- **Trade-off:** Requires Origin/Referer + `X-SAVORA-Client: web` header validation on `/auth/refresh` and `/auth/logout`.

## ADR-005: Isolated `REQUIRES_NEW` Idempotency + Pessimistic Slot Locking + Expiry
- **Decision:** Use a non-transactional `ReservationOrchestrator` calling a `REQUIRES_NEW` `ReservationCreationTxService` (with `PESSIMISTIC_WRITE` on `table_slots` and `UNIQUE(user_id, idempotency_key)` + `request_hash`), paired with a 5-minute `ReservationExpiryJob` locking `reservations` → `table_slots`.
- **Reason:** Avoids Spring's `UnexpectedRollbackException` trap on simultaneous duplicate requests, prevents overbooking, and ensures unanswered `PENDING` bookings release seats exactly once.

## ADR-006: Verified-Only Bookings & Reviews (One Review Per Customer Per Branch)
- **Decision:** Only admin-verified SAVORA branches (`is_verified = true`) accept reviews (`UNIQUE(user_id, branch_id)`, editable) and bookings (`is_bookable = true`). External Foursquare places are lazily stubbed (`is_verified = false`, `is_bookable = false`).
- **Reason:** Unifies all endpoints around `BIGINT branchId` while preventing booking/review abuse on unverified third-party venues.

## ADR-007: Deferred Third-Party Integrations Behind Service Interfaces
- **Decision:** Abstract Foursquare (`PlaceDiscoveryProvider`), Cloudinary (`MediaStorageService`), and FCM (`PushNotificationService`) behind Java interfaces for MVP.
- **Reason:** Allows deterministic MVP development and testing using MySQL seed/owner data before wiring external keys in Phase 8.
