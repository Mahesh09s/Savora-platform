# SAVORA — REST API Specification (`/api/v1`)

---

## 1. Standard Response, Pagination & Error Formats

- **Success:** `{"success": true, "data": { ... }, "timestamp": "2026-12-30T08:30:00Z"}`
- **Paginated (`data`):** `{"items": [...], "page": 0, "size": 20, "totalItems": 42, "totalPages": 3, "hasNext": true}`
- **Error:** `{"success": false, "error": {"code": "SLOT_FULL", "message": "...", "fieldErrors": {}}, "timestamp": "..."}`

---

## 2. Authentication Endpoints (`/api/v1/auth`)

| Method & URL | Auth | Purpose |
| :--- | :--- | :--- |
| `POST /api/v1/auth/register` | Public | Register customer (`ROLE_CUSTOMER`) |
| `POST /api/v1/owner/register` | Public | Register restaurant owner (`ROLE_OWNER`) + business profile |
| `POST /api/v1/auth/login` | Public | Login (`X-SAVORA-Client: web \| android`); issues JWT + refresh cookie/token |
| `POST /api/v1/auth/refresh` | Public (Cookie / Token) | Rotate refresh token & issue new access JWT |
| `POST /api/v1/auth/logout` | Authenticated | Revoke refresh token family & clear web cookie |
| `POST /api/v1/auth/forgot-password` | Public | Trigger 6-digit OTP (generic `200`) |
| `POST /api/v1/auth/verify-otp` | Public | Verify OTP & reset password |

---

## 3. Customer Profile, Cuisines & Notifications

| Method & URL | Role | Purpose |
| :--- | :--- | :--- |
| `GET /api/v1/profile` | Authenticated | Get profile & preferences |
| `PUT /api/v1/profile` | Authenticated | Update name, phone, default city/lat/lng, radius |
| `DELETE /api/v1/profile` | `ROLE_CUSTOMER` | Soft-delete account & anonymize PII |
| `GET /api/v1/cuisines` | Public | List all cuisines |
| `PUT /api/v1/profile/cuisines` | `ROLE_CUSTOMER` | Save preferred cuisine IDs |
| `GET /api/v1/notifications` | Authenticated | Paginated in-app notifications |
| `PATCH /api/v1/notifications/{id}/read` | Authenticated | Mark notification read |
| `POST /api/v1/notifications/device-token` | Authenticated | Register Android FCM token |

---

## 4. Discovery, Details, Favorites & Reviews

| Method & URL | Role | Purpose |
| :--- | :--- | :--- |
| `GET /api/v1/restaurants/search` | Public | Search/filter (`lat`, `lng`, `radiusKm`, `q`, `cuisineIds`, `mood`, `maxCostForTwo`, `minRating`, `priceTier`, `openNow`, `hiddenGems`, `sort`, `page`, `size`) |
| `GET /api/v1/restaurants/{branchId}` | Public | Branch details, hours, cuisines, images, `isVerified`, `isBookable` |
| `GET /api/v1/restaurants/{branchId}/menu` | Public | Categorized menus & items (`dietaryTag` filter) |
| `GET /api/v1/restaurants/{branchId}/slots?date=YYYY-MM-DD` | Public | Live slot availability (`isBookable = true` only) |
| `GET /api/v1/favorites` | `ROLE_CUSTOMER` | List saved favorite branches |
| `POST /api/v1/favorites/{branchId}` | `ROLE_CUSTOMER` | Add favorite (`201`) |
| `DELETE /api/v1/favorites/{branchId}` | `ROLE_CUSTOMER` | Remove favorite (`200`) |
| `GET /api/v1/restaurants/{branchId}/reviews` | Public | Paginated `VISIBLE` reviews + rating summary |
| `POST /api/v1/restaurants/{branchId}/reviews` | `ROLE_CUSTOMER` | Create review (1 per customer per branch; requires `isVerified = true`, else `409 BRANCH_NOT_VERIFIED` or `409 REVIEW_ALREADY_EXISTS`) |
| `PUT /api/v1/restaurants/{branchId}/reviews/{reviewId}` | `ROLE_CUSTOMER` | Edit own existing review (recalculates branch rating rollup) |

---

## 5. Reservations (`/api/v1/reservations`)

| Method & URL | Role | Purpose |
| :--- | :--- | :--- |
| `POST /api/v1/reservations` | `ROLE_CUSTOMER` | Create `PENDING` booking (`Idempotency-Key` required; `isBookable = true` required; returns `201` or idempotent `200`) |
| `GET /api/v1/reservations/me?status=&page=0&size=20` | `ROLE_CUSTOMER` | Customer booking history |
| `GET /api/v1/reservations/{id}` | `ROLE_CUSTOMER` | Single reservation details (owner of booking only) |
| `PATCH /api/v1/reservations/{id}/cancel` | `ROLE_CUSTOMER` | Cancel `PENDING`/`CONFIRMED` reservation & release capacity |

---

## 6. Owner Endpoints (`/api/v1/owner`) — `ROLE_OWNER`

| Method & URL | Purpose |
| :--- | :--- |
| `GET /api/v1/owner/dashboard` | Today's bookings, pending count, average rating, trend metrics |
| `GET /api/v1/owner/restaurants` | List owner's restaurants & verification statuses |
| `POST /api/v1/owner/restaurants` | Register restaurant & submit verification document |
| `PUT /api/v1/owner/restaurants/{restaurantId}` | Update restaurant profile |
| `GET /api/v1/owner/branches/{branchId}` | Get branch details |
| `POST /api/v1/owner/branches` | Add branch (`timezone`, `lat`, `lng`, `seatingCapacity`) |
| `PUT /api/v1/owner/branches/{branchId}` | Update branch details |
| `PUT /api/v1/owner/branches/{branchId}/menu` | Update menus & items |
| `PUT /api/v1/owner/branches/{branchId}/hours` | Update operating hours (incl. `spans_midnight`) |
| `PUT /api/v1/owner/branches/{branchId}/slots` | Configure/update slot capacities |
| `POST /api/v1/owner/images/signature` | Generate signed upload parameters (`MediaStorageService`) |
| `POST /api/v1/owner/branches/{branchId}/images` | Save uploaded image URL & `storagePublicId` |
| `DELETE /api/v1/owner/images/{imageId}` | Remove branch image |
| `GET /api/v1/owner/reservations` | Paginated branch reservations |
| `PATCH /api/v1/owner/reservations/{id}/status` | Transition to `CONFIRMED`, `DECLINED`, `COMPLETED`, or `CANCELLED` |

---

## 7. Admin Endpoints (`/api/v1/admin`) — `ROLE_ADMIN`

| Method & URL | Purpose |
| :--- | :--- |
| `GET /api/v1/admin/dashboard` | Platform KPIs (users, verified branches, daily bookings, pending verifications) |
| `GET /api/v1/admin/users?role=&status=&q=&page=0&size=20` | List/search customers & owners |
| `PATCH /api/v1/admin/users/{id}/status` | Toggle `ACTIVE` / `SUSPENDED` (writes `audit_logs`) |
| `GET /api/v1/admin/restaurants?status=&verified=&page=0&size=20` | List/manage restaurants & branches |
| `GET /api/v1/admin/verifications?status=PENDING` | Verification queue |
| `PATCH /api/v1/admin/verifications/{id}` | `APPROVED` / `REJECTED` (syncs restaurant + owner status, writes `audit_logs`) |
| `GET /api/v1/admin/reviews?status=&page=0&size=20` | Review moderation queue |
| `PATCH /api/v1/admin/reviews/{id}/moderate` | Toggle `VISIBLE` / `HIDDEN` (recalculates rating & writes `audit_logs`) |
| `POST / PUT / DELETE /api/v1/admin/cuisines` | Manage cuisine taxonomy |
| `GET /api/v1/admin/audit-logs` | Paginated immutable audit log viewer |
