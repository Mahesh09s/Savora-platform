# SAVORA — System Architecture

**Product:** SAVORA (*Discover. Dine. Delight.*)  
**Positioning:** *Find the right meal, not just the nearest restaurant.*  
**Repository:** `savora-platform/`

---

## 1. Overall Architecture

SAVORA is a **modular monolith** platform with a single **Spring Boot 4** REST API and **MySQL 8.4 LTS** database serving both the native **Android** application and the responsive **React** web application.

```mermaid
flowchart LR
    subgraph Clients["Client Applications"]
        AND["Android App<br/>Java 17 · AndroidX · Material 3<br/>MVVM · Retrofit · Room"]
        WEB["Web App (Vercel)<br/>React 19 · Vite 8 · TypeScript · Tailwind 4<br/>TanStack Query · Axios"]
    end

    subgraph API["Spring Boot 4 Backend (Modular Monolith)"]
        SEC["Security & Rate-Limit Filter<br/>JWT · RBAC · CSRF/CORS · Bucket4j"]
        MOD["Domain Modules<br/>auth · user · catalog · engagement<br/>booking · owner · admin"]
        INT["Integration Interfaces<br/>PlaceDiscoveryProvider · MediaStorageService<br/>PushNotificationService"]
        SEC --> MOD --> INT
    end

    subgraph Data["Persistence & Deferred External Services"]
        DB[("MySQL 8.4 LTS<br/>Flyway Migrations")]
        CACHE["Caffeine In-Memory Cache"]
        EXT["Deferred Phase 8 Providers<br/>Foursquare · Google Maps · Cloudinary · FCM"]
    end

    AND -->|"HTTPS JSON + Bearer JWT"| SEC
    WEB -->|"HTTPS JSON + Bearer JWT<br/>+ HttpOnly Refresh Cookie"| SEC
    MOD --> DB
    MOD --> CACHE
    INT -.->|"Abstracted behind interfaces"| EXT
```

---

## 2. Client-to-Backend Communication

| Aspect | Android Client | Web Client |
| :--- | :--- | :--- |
| **Transport** | HTTPS REST (`/api/v1/*`) via Retrofit + OkHttp | HTTPS REST (`/api/v1/*`) via Axios (Vite `server.proxy` in dev; Vercel `/api/*` rewrite or custom shared domain in prod) |
| **Client Header** | `X-SAVORA-Client: android` | `X-SAVORA-Client: web` |
| **Access Token** | Short-lived JWT (15 min) in `EncryptedSharedPreferences` | Short-lived JWT (15 min) in React memory only |
| **Refresh Token** | 14-day opaque token in `EncryptedSharedPreferences` | 14-day opaque token in `HttpOnly; SameSite=Lax; Path=/api/v1/auth` cookie (`Secure=true` in prod, `false` over local HTTP dev) |
| **Offline Support** | Room database caches Favorites + sync queue | TanStack Query in-memory/session cache |

---

## 3. Spring Boot Module Boundaries (`com.savora.api`)

| Package / Module | Responsibilities |
| :--- | :--- |
| `config` | Security filter chain, CORS, Caffeine cache, SpringDoc OpenAPI 3.3, Jackson 3 |
| `security` | JWT issuance/validation, refresh token hashing, `UserDetailsService`, CSRF/Origin checks, `bucket4j-core` rate-limit filter |
| `exception` | Global `@RestControllerAdvice`, domain exceptions, standard error envelope |
| `auth` | Registration, login, refresh rotation, logout, forgot-password OTP, scheduled token/OTP purge |
| `user` | Customer profile, soft-delete/anonymization, cuisine preferences, in-app notifications, device tokens |
| `catalog` | Restaurants, branches, cuisines, mood tags, menus, search/filters, hidden gems |
| `engagement` | Favorites, verified-branch reviews (one per customer per branch + edit), transactional rating/review-count rollups |
| `booking` | Table slot pre-generation, `PESSIMISTIC_WRITE` locking, `Idempotency-Key` orchestrator, cancellation/expiry capacity release |
| `owner` | Owner registration, restaurant/branch/menu/hours/slot/image CRUD, dashboard KPIs, booking approval/decline |
| `admin` | Verification queue (syncing restaurant & owner status), review moderation, user status, cuisine CRUD, dashboard, audit logs |
| `integration` | Service interfaces (`PlaceDiscoveryProvider`, `MediaStorageService`, `PushNotificationService`) + MVP local/stub implementations |

---

## 4. Verified Technology Stack

| Layer | Technology & Verified Stable Version | Compatibility & Selection Rationale |
| :--- | :--- | :--- |
| **Backend** | Java **17 LTS** (`17.0.21.1`), **Spring Boot 4.0.x** (Spring Framework 7, Jakarta EE 11, Hibernate 7, Jackson 3), Spring Security, **Flyway** (Spring Boot managed), **SpringDoc OpenAPI `3.3.0`**, **`bucket4j-core`** (filter-wired), Caffeine | Spring Boot 3.5.x OSS support ended June 30, 2026. Spring Boot 4.0.x provides active OSS security patches, native Java 17 LTS support, compatible managed Flyway, and SpringDoc `3.3.0` (built for Spring Boot 4 + Jackson 3). `bucket4j-core` is wired via `OncePerRequestFilter` + Caffeine to avoid starter auto-config coupling. |
| **Database** | **MySQL 8.4 LTS** | Canonical Flyway migrations in `backend/src/main/resources/db/migration/`; `database/` holds dev seed scripts (`seeds/`) and reference DBA scripts. |
| **Android** | Java **17**, AGP **8.13.x**, Gradle **8.13**, `compileSdk 35`, `targetSdk 35`, `minSdk 24`, AndroidX, Material Components 3, Jetpack Navigation, Retrofit 2, Room 2.6, Glide, Fused Location Provider | Single-Activity MVVM + Repository pattern. |
| **Web** | React **19.3.x**, Vite **8.4.x**, TypeScript **5.x**, Tailwind CSS **4.3.x**, React Router, Axios, TanStack Query, React Hook Form + Zod | Deployed on Vercel with SPA rewrites and `/api/*` proxy. |

---

## 5. Deployment Overview

- **Development:** Local MySQL 8.4, Spring Boot on `localhost:8080`, Vite on `localhost:5173` (proxying `/api` to `localhost:8080` with `savora.auth.cookie-secure=false`), Android Emulator (`10.0.2.2:8080`).
- **Staging / Production:**
  - **Web:** Vercel (`web/` root) with `/api/:path*` rewrite or custom shared domain (`savora.app` + `api.savora.app`) so `HttpOnly; Secure` refresh cookies remain first-party.
  - **Backend & MySQL:** Hosting provider (Railway, Render, or AWS) evaluated in Phase 10 based on cost and managed MySQL 8.4 support, with TLS, Actuator health checks, and automated daily DB snapshots.
