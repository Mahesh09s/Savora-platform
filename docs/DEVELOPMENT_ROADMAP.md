# SAVORA — Development Roadmap & Testing Strategy

---

## 1. Development Phases & Dependencies

| Phase | Scope | Key Dependencies |
| :--- | :--- | :--- |
| **Phase 1–4** | Product Plan, Brand/UI/UX, Environment Setup, Audited Architecture Docs | Local MySQL 8.4 running before Phase 5 |
| **Phase 5** | **Backend (Spring Boot 4):** Flyway (`backend/src/main/resources/db/migration/`) → Auth/JWT/RBAC → Catalog/Search → Favorites/Reviews → Reservations/Locking/Expiry → Owner/Admin APIs | Phase 4 |
| **Phase 6** | **Android:** AndroidX + Material 3 shell → Auth → Home/Explore/Details/Menu/Reviews → Favorites (Room sync) → Reservations | Phase 5 API |
| **Phase 7** | **Web:** Vite 8 + React 19 + Tailwind 4 → Auth (`HttpOnly` cookie + Vite proxy) → Customer pages → Owner Portal → Admin Console | Phase 5 API |
| **Phase 8** | **Third-Party Integrations:** Foursquare `PlaceDiscoveryProvider`, Cloudinary `MediaStorageService`, Firebase `PushNotificationService`, Google Maps | Phase 5–7 |
| **Phase 9** | **Testing & Security Hardening:** Unit, integration, concurrency, UI, E2E & OWASP checks | Phase 5–8 |
| **Phase 10–11** | **Deployment & Final Review:** Hosting evaluation, Vercel deploy, signed Android release, final sign-off | Phase 9 |

---

## 2. MVP vs. Future Features

- **MVP (Build First):**
  - Auth (Register, Owner Register, Login, JWT + Refresh Rotation, OTP Reset, RBAC, Account Soft-Delete).
  - Discovery & Search (Location, Mood tags, Smart Budget Matcher, Cuisines, Hidden Gems, Pagination).
  - Restaurant Details, Smart Menu Explorer, Gallery, Reviews (one per customer per verified branch + edit).
  - Synced Favorites (with Android Room offline cache).
  - Live-Slot Table Reservations (with `REQUIRES_NEW` idempotency orchestrator, `PESSIMISTIC_WRITE` locking, `PENDING` expiry job, Owner approval).
  - Owner Portal & Admin Console on Web; `/help` & `/privacy` pages.
- **Phase 2 / Future (Deferred):**
  - Restaurant Comparison, Group Voting & Group Dining, Swipe Discovery, Photo Reviews, Offers/Promotions, Trending Insights, AI Food Assistant, Digital Waitlist, Loyalty & Rewards, Verified Diner review badges.

---

## 3. Testing Strategy

- **Backend (`backend/`):**
  - JUnit 5 + Mockito unit tests for services (booking state machine, overnight hours, rating rollup, OTP limits).
  - `@WebMvcTest` for RBAC (`401`/`403`), Bean Validation (`400`), and CSRF/Origin checks.
  - **MySQL 8.4 Integration & Concurrency Tests** (Testcontainers MySQL or local MySQL): parallel thread tests proving `PESSIMISTIC_WRITE`, `REQUIRES_NEW` idempotency, and concurrent confirm/cancel/expiry safety.
- **Android (`android/`):**
  - JUnit unit tests for ViewModels and Repositories; Room in-memory DAO tests; Espresso/Navigation UI & permission tests.
- **Web (`web/`):**
  - Vitest + React Testing Library for forms, protected routes, and Axios 401 refresh queue; responsive viewport verification.
- **End-to-End:** Register → Login → Search → Details → Favorite → Reserve → Owner Confirm → Customer Review/Edit.
