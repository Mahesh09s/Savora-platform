# SAVORA — Security Design

---

## 1. Authentication Flows (Android & Web)

```mermaid
sequenceDiagram
    participant C as Client (Android / Web)
    participant API as Spring Boot Security
    participant DB as MySQL (users, refresh_tokens)

    C->>API: POST /api/v1/auth/login (email, password, X-SAVORA-Client)
    API->>DB: Verify BCrypt(12) password & ACTIVE status
    API->>DB: Store SHA-256(refreshToken) + family_id
    alt Web Client
        API-->>C: 200 JSON { accessToken } + Set-Cookie: savora_rt (HttpOnly; SameSite=Lax)
    else Android Client
        API-->>C: 200 JSON { accessToken, refreshToken }
    end
```

---

## 2. JWT & Refresh-Token Management

- **Access Token (JWT):** `HS256` (minimum 256-bit secret via env var) or `RS256`, **15-minute TTL**. Claims: `sub` (userId), `email`, `roles`, `iat`, `exp`.
- **Refresh Token Rotation & Reuse Detection:**
  - Opaque 256-bit random token, **14-day TTL**, stored in `refresh_tokens` as `SHA-256(token)` with `family_id`.
  - Every `POST /api/v1/auth/refresh` revokes the presented token (`revoked_at = NOW()`), issues a new token in the same `family_id`, and links `replaced_by_id`.
  - **Reuse Detection:** Presenting an already-revoked token revokes the entire `family_id` and returns `401 TOKEN_REUSE_DETECTED`.
- **Storage Rules:**
  - **Web:** Refresh token is **never** stored in `localStorage` or `sessionStorage`; it lives solely in an `HttpOnly; SameSite=Lax; Path=/api/v1/auth` cookie (`savora.auth.cookie-secure=${COOKIE_SECURE:true}` — `true` in production HTTPS, `false` only in local HTTP `dev` profile). Access token stays in React memory.
  - **Android:** Stored in `EncryptedSharedPreferences` (Android Keystore).

---

## 3. Role-Based Access Control (RBAC)

- **Roles:** `ROLE_CUSTOMER`, `ROLE_OWNER`, `ROLE_ADMIN`.
- **Server-Side Enforcement:**
  - `SecurityFilterChain` route rules + `@PreAuthorize("hasRole('...')")`.
  - **Resource Ownership:** `OwnerService` verifies `branch.restaurant.owner.user.id == currentUserId`; `ReservationService` ensures customers can only view/cancel their own reservations; `ReviewService` ensures customers can only edit their own review.
  - **Verified Branch Guard:** `POST /api/v1/reservations` rejects `is_bookable = false` (`409 BRANCH_NOT_BOOKABLE`); `POST /api/v1/restaurants/{branchId}/reviews` rejects `is_verified = false` (`409 BRANCH_NOT_VERIFIED`).

---

## 4. CSRF & CORS Protection

- **CORS:** Strict allowlist (`savora.cors.allowed-origins`) permitting only configured Vercel origin(s) and `http://localhost:5173` with `allowCredentials = true`.
- **Web Proxy & CSRF Strategy:**
  - Local dev uses Vite `server.proxy` (`/api` → `http://localhost:8080`). Production uses Vercel `/api/:path*` rewrite or a shared custom domain (`savora.app` + `api.savora.app`) so cookies are same-origin/same-site.
  - Stateless Bearer JWT endpoints are immune to CSRF.
  - Cookie-authenticated endpoints (`POST /api/v1/auth/refresh` and `POST /api/v1/auth/logout` when `X-SAVORA-Client: web`) enforce **Origin/Referer allowlist validation** + require the custom header `X-SAVORA-Client: web`.

---

## 5. Password Security & OTP Reset

- **Hashing:** `BCryptPasswordEncoder(12)`.
- **Forgot Password / OTP:** Generic `200` response (no email enumeration); 6-digit OTP stored as `SHA-256` in `password_reset_otps` with **10-minute TTL** and **max 5 attempts**.
- **Scheduled Cleanup:** Daily `@Scheduled` purge removes expired `refresh_tokens` and `password_reset_otps` older than 7 days.

---

## 6. API Security, Rate Limiting & Secret Management

- **Rate Limiting (`bucket4j-core`):** Implemented via a custom `OncePerRequestFilter` + Caffeine cache (avoiding `bucket4j-spring-boot-starter` Spring Boot 4 auto-config mismatches): `/api/v1/auth/**` (10 req/min), `/api/v1/restaurants/search` (60 req/min), `/api/v1/reservations` (20 req/min).
- **SQL Injection:** Parameterized Spring Data JPA / JPQL queries only.
- **Secrets:** Environment variables only (`DB_PASSWORD`, `JWT_SECRET`, `FOURSQUARE_API_KEY`, `CLOUDINARY_API_SECRET`, `FIREBASE_CREDENTIALS`); never committed to Git or shipped in Android/Web clients. `foody.jks` is never touched.
