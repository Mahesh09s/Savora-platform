# SAVORA — Database Design (MySQL 8.4 LTS)

Canonical Flyway migrations live in `backend/src/main/resources/db/migration/` (`V1__init.sql`, etc.). The `database/` directory holds development seed scripts (`database/seeds/`) and reference DBA utilities.

---

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o{ user_roles : has
    roles ||--o{ user_roles : grants
    users ||--o| customer_profiles : has
    users ||--o| restaurant_owners : has
    users ||--o{ refresh_tokens : owns
    users ||--o{ password_reset_otps : requests
    users ||--o{ user_device_tokens : registers
    users ||--o{ customer_cuisine_preferences : prefers
    cuisines ||--o{ customer_cuisine_preferences : selected_by
    users ||--o{ favorites : saves
    users ||--o{ reviews : writes
    users ||--o{ reservations : books
    users ||--o{ notifications : receives
    users ||--o{ audit_logs : performs

    restaurant_owners ||--o{ restaurants : owns
    restaurants ||--o{ restaurant_branches : operates
    restaurants ||--o{ admin_verifications : undergoes
    restaurant_branches ||--o{ restaurant_cuisines : tagged
    cuisines ||--o{ restaurant_cuisines : categorizes
    restaurant_branches ||--o{ branch_moods : tagged
    mood_tags ||--o{ branch_moods : classifies
    restaurant_branches ||--o{ menus : offers
    menus ||--o{ menu_items : contains
    restaurant_branches ||--o{ restaurant_images : displays
    restaurant_branches ||--o{ restaurant_operating_hours : opens
    restaurant_branches ||--o{ table_slots : allocates
    restaurant_branches ||--o{ favorites : bookmarked_in
    restaurant_branches ||--o{ reviews : reviewed_in
    restaurant_branches ||--o{ reservations : booked_at
    table_slots ||--o{ reservations : fulfills
    reservations ||--o{ reservation_status_history : logs
```

---

## 2. Complete Table & Column Specifications

### 2.1 Identity & Authentication
- **`users`**: `id` (`BIGINT PK AI`), `email` (`VARCHAR(255) UNIQUE NOT NULL`), `password_hash` (`VARCHAR(255) NOT NULL`), `full_name` (`VARCHAR(120) NOT NULL`), `status` (`ENUM('ACTIVE','SUSPENDED','DELETED') NOT NULL DEFAULT 'ACTIVE'`), `deleted_at` (`TIMESTAMP NULL`), `created_at` (`TIMESTAMP NOT NULL`), `updated_at` (`TIMESTAMP NOT NULL`).
- **`roles`**: `id` (`INT PK AI`), `name` (`ENUM('ROLE_CUSTOMER','ROLE_OWNER','ROLE_ADMIN') UNIQUE NOT NULL`).
- **`user_roles`**: `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `role_id` (`INT FK -> roles.id ON DELETE RESTRICT`), **PK** `(user_id, role_id)`.
- **`refresh_tokens`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `token_hash` (`CHAR(64) UNIQUE NOT NULL`), `family_id` (`CHAR(36) NOT NULL`), `client_type` (`ENUM('WEB','ANDROID') NOT NULL`), `expires_at` (`TIMESTAMP NOT NULL`), `revoked_at` (`TIMESTAMP NULL`), `replaced_by_id` (`BIGINT NULL`), `created_at` (`TIMESTAMP NOT NULL`). **Indexes:** `(user_id, family_id)`, `(expires_at)`.
- **`password_reset_otps`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `otp_hash` (`CHAR(64) NOT NULL`), `expires_at` (`TIMESTAMP NOT NULL`), `attempt_count` (`INT NOT NULL DEFAULT 0`), `used_at` (`TIMESTAMP NULL`), `created_at` (`TIMESTAMP NOT NULL`). **Indexes:** `(user_id, expires_at)`, `(expires_at)`.
- **`user_device_tokens`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `fcm_token` (`VARCHAR(512) UNIQUE NOT NULL`), `platform` (`ENUM('ANDROID') NOT NULL`), `updated_at` (`TIMESTAMP NOT NULL`).

### 2.2 Profiles & Owners
- **`customer_profiles`**: `user_id` (`BIGINT PK FK -> users.id ON DELETE CASCADE`), `phone` (`VARCHAR(32) NULL`), `avatar_url` (`VARCHAR(512) NULL`), `default_city` (`VARCHAR(100) NULL`), `default_lat` (`DECIMAL(9,6) NULL`), `default_lng` (`DECIMAL(9,6) NULL`), `preferred_radius_km` (`INT NOT NULL DEFAULT 10`).
- **`restaurant_owners`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT UNIQUE FK -> users.id ON DELETE RESTRICT`), `business_name` (`VARCHAR(160) NOT NULL`), `business_phone` (`VARCHAR(32) NOT NULL`), `registration_number` (`VARCHAR(80) NULL`), `verification_status` (`ENUM('PENDING','APPROVED','REJECTED') NOT NULL DEFAULT 'PENDING'`), `created_at` (`TIMESTAMP NOT NULL`).
  - *Verification Sync Rule:* `admin_verifications` governs per-restaurant approval (`restaurant_id`). When an admin approves a restaurant, `restaurants.is_verified = TRUE` and `restaurant_branches.is_verified = TRUE` (plus `is_bookable = TRUE` once hours/slots are configured), and if `restaurant_owners.verification_status != 'APPROVED'`, it is atomically updated to `'APPROVED'`.

### 2.3 Restaurant Catalog & Menus
- **`restaurants`**: `id` (`BIGINT PK AI`), `owner_id` (`BIGINT NULL FK -> restaurant_owners.id ON DELETE RESTRICT`), `name` (`VARCHAR(160) NOT NULL`), `slug` (`VARCHAR(180) UNIQUE NOT NULL`), `description` (`TEXT NULL`), `price_tier` (`TINYINT NOT NULL CHECK (price_tier BETWEEN 1 AND 4)`), `avg_cost_for_two` (`DECIMAL(10,2) NULL`), `is_verified` (`BOOLEAN NOT NULL DEFAULT FALSE`), `status` (`ENUM('ACTIVE','ARCHIVED') NOT NULL DEFAULT 'ACTIVE'`), `created_at` (`TIMESTAMP NOT NULL`).
- **`restaurant_branches`**: `id` (`BIGINT PK AI`), `restaurant_id` (`BIGINT FK -> restaurants.id ON DELETE RESTRICT`), `branch_name` (`VARCHAR(160) NOT NULL`), `address` (`VARCHAR(300) NOT NULL`), `city` (`VARCHAR(100) NOT NULL`), `lat` (`DECIMAL(9,6) NOT NULL`), `lng` (`DECIMAL(9,6) NOT NULL`), `timezone` (`VARCHAR(64) NOT NULL DEFAULT 'UTC'`), `external_fsq_id` (`VARCHAR(64) UNIQUE NULL`), `is_verified` (`BOOLEAN NOT NULL DEFAULT FALSE`), `is_bookable` (`BOOLEAN NOT NULL DEFAULT FALSE`), `avg_rating` (`DECIMAL(3,2) NOT NULL DEFAULT 0.00`), `review_count` (`INT NOT NULL DEFAULT 0`), `seating_capacity` (`INT NOT NULL DEFAULT 0`), `status` (`ENUM('ACTIVE','INACTIVE','ARCHIVED') NOT NULL DEFAULT 'ACTIVE'`), `created_at` (`TIMESTAMP NOT NULL`).
  - **Indexes:** `(city, status)`, `(lat, lng)`, `(avg_rating DESC, review_count DESC)`, `(is_verified, is_bookable)`.
- **`cuisines`**: `id` (`INT PK AI`), `name` (`VARCHAR(80) UNIQUE NOT NULL`), `slug` (`VARCHAR(80) UNIQUE NOT NULL`), `icon_url` (`VARCHAR(512) NULL`).
- **`restaurant_cuisines`**: `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `cuisine_id` (`INT FK -> cuisines.id ON DELETE RESTRICT`), **PK** `(branch_id, cuisine_id)`. **Index:** `(cuisine_id, branch_id)`.
- **`customer_cuisine_preferences`**: `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `cuisine_id` (`INT FK -> cuisines.id ON DELETE CASCADE`), **PK** `(user_id, cuisine_id)`.
- **`mood_tags`**: `id` (`INT PK AI`), `code` (`VARCHAR(40) UNIQUE NOT NULL`), `label` (`VARCHAR(80) NOT NULL`).
- **`branch_moods`**: `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `mood_id` (`INT FK -> mood_tags.id ON DELETE RESTRICT`), **PK** `(branch_id, mood_id)`.
- **`menus`**: `id` (`BIGINT PK AI`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `title` (`VARCHAR(100) NOT NULL`), `is_active` (`BOOLEAN NOT NULL DEFAULT TRUE`), `display_order` (`INT NOT NULL DEFAULT 0`).
- **`menu_items`**: `id` (`BIGINT PK AI`), `menu_id` (`BIGINT FK -> menus.id ON DELETE CASCADE`), `name` (`VARCHAR(140) NOT NULL`), `description` (`VARCHAR(500) NULL`), `price` (`DECIMAL(10,2) NOT NULL CHECK (price >= 0)`), `dietary_tag` (`ENUM('NONE','VEG','VEGAN','GF') NOT NULL DEFAULT 'NONE'`), `is_recommended` (`BOOLEAN NOT NULL DEFAULT FALSE`), `is_available` (`BOOLEAN NOT NULL DEFAULT TRUE`).
- **`restaurant_images`**: `id` (`BIGINT PK AI`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `storage_public_id` (`VARCHAR(255) NULL`), `image_url` (`VARCHAR(512) NOT NULL`), `is_primary` (`BOOLEAN NOT NULL DEFAULT FALSE`), `display_order` (`INT NOT NULL DEFAULT 0`).
- **`restaurant_operating_hours`**: `id` (`BIGINT PK AI`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `day_of_week` (`TINYINT NOT NULL CHECK (day_of_week BETWEEN 1 AND 7)`), `open_time` (`TIME NULL`), `close_time` (`TIME NULL`), `is_closed` (`BOOLEAN NOT NULL DEFAULT FALSE`), `spans_midnight` (`BOOLEAN NOT NULL DEFAULT FALSE`), **UNIQUE** `(branch_id, day_of_week)`.

### 2.4 Engagement, Reservations & Governance
- **`favorites`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE CASCADE`), `created_at` (`TIMESTAMP NOT NULL`), **UNIQUE** `(user_id, branch_id)`.
- **`reviews`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE RESTRICT`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE RESTRICT`), `rating` (`TINYINT NOT NULL CHECK (rating BETWEEN 1 AND 5)`), `comment` (`TEXT NOT NULL`), `visit_type` (`ENUM('DINE_IN','FAMILY','DATE_NIGHT','SOLO','BUSINESS') NULL`), `moderation_status` (`ENUM('VISIBLE','HIDDEN') NOT NULL DEFAULT 'VISIBLE'`), `created_at` (`TIMESTAMP NOT NULL`), `updated_at` (`TIMESTAMP NOT NULL`).
  - **Constraints & Indexes:** **UNIQUE** `(user_id, branch_id)` (one review per customer per branch; editable via `PUT`), **Index** `(branch_id, moderation_status, created_at DESC)`.
  - *Eligibility Rule:* Only authenticated `ROLE_CUSTOMER` users may review `is_verified = TRUE` branches. A `COMPLETED` reservation is **not** required in MVP (so discovery-first diners can review verified venues), though future releases may surface a *"Verified Diner"* badge when a `COMPLETED` reservation exists.
- **`table_slots`**: `id` (`BIGINT PK AI`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE RESTRICT`), `slot_date` (`DATE NOT NULL`), `slot_time` (`TIME NOT NULL`), `max_capacity` (`INT NOT NULL CHECK (max_capacity >= 0)`), `booked_capacity` (`INT NOT NULL DEFAULT 0 CHECK (booked_capacity >= 0 AND booked_capacity <= max_capacity)`), `version` (`BIGINT NOT NULL DEFAULT 0`), **UNIQUE** `(branch_id, slot_date, slot_time)`.
- **`reservations`**: `id` (`BIGINT PK AI`), `booking_code` (`VARCHAR(16) UNIQUE NOT NULL`), `user_id` (`BIGINT FK -> users.id ON DELETE RESTRICT`), `branch_id` (`BIGINT FK -> restaurant_branches.id ON DELETE RESTRICT`), `slot_id` (`BIGINT FK -> table_slots.id ON DELETE RESTRICT`), `idempotency_key` (`VARCHAR(64) NOT NULL`), `request_hash` (`CHAR(64) NOT NULL`), `reservation_date` (`DATE NOT NULL`), `reservation_time` (`TIME NOT NULL`), `party_size` (`INT NOT NULL CHECK (party_size BETWEEN 1 AND 20)`), `status` (`ENUM('PENDING','CONFIRMED','CANCELLED','COMPLETED','DECLINED','EXPIRED') NOT NULL DEFAULT 'PENDING'`), `expires_at` (`TIMESTAMP NULL`), `special_requests` (`VARCHAR(500) NULL`), `created_at` (`TIMESTAMP NOT NULL`), `updated_at` (`TIMESTAMP NOT NULL`).
  - **Constraints & Indexes:** **UNIQUE** `(user_id, idempotency_key)`, **Index** `(user_id, reservation_date DESC)`, **Index** `(branch_id, reservation_date, status)`, **Index** `(status, expires_at)`.
- **`reservation_status_history`**: `id` (`BIGINT PK AI`), `reservation_id` (`BIGINT FK -> reservations.id ON DELETE RESTRICT`), `old_status` (`VARCHAR(20) NULL`), `new_status` (`VARCHAR(20) NOT NULL`), `changed_by` (`BIGINT NULL FK -> users.id ON DELETE RESTRICT`), `reason` (`VARCHAR(255) NULL`), `changed_at` (`TIMESTAMP NOT NULL`).
- **`notifications`**: `id` (`BIGINT PK AI`), `user_id` (`BIGINT FK -> users.id ON DELETE CASCADE`), `title` (`VARCHAR(160) NOT NULL`), `body` (`VARCHAR(500) NOT NULL`), `type` (`ENUM('RESERVATION','SYSTEM','MODERATION') NOT NULL`), `reference_id` (`BIGINT NULL`), `is_read` (`BOOLEAN NOT NULL DEFAULT FALSE`), `created_at` (`TIMESTAMP NOT NULL`). **Index:** `(user_id, is_read, created_at DESC)`.
- **`admin_verifications`**: `id` (`BIGINT PK AI`), `restaurant_id` (`BIGINT FK -> restaurants.id ON DELETE RESTRICT`), `reviewed_by` (`BIGINT NULL FK -> users.id ON DELETE RESTRICT`), `status` (`ENUM('PENDING','APPROVED','REJECTED') NOT NULL DEFAULT 'PENDING'`), `document_url` (`VARCHAR(512) NOT NULL`), `notes` (`VARCHAR(500) NULL`), `created_at` (`TIMESTAMP NOT NULL`), `reviewed_at` (`TIMESTAMP NULL`).
- **`audit_logs`**: `id` (`BIGINT PK AI`), `actor_user_id` (`BIGINT FK -> users.id ON DELETE RESTRICT`), `action` (`VARCHAR(80) NOT NULL`), `target_type` (`VARCHAR(60) NOT NULL`), `target_id` (`BIGINT NOT NULL`), `metadata_json` (`JSON NULL`), `ip_address` (`VARCHAR(45) NULL`), `created_at` (`TIMESTAMP NOT NULL`). **Index:** `(actor_user_id, created_at DESC)`.

---

## 3. Soft-Delete, Retention & Scheduled Purge Policy
- **No Hard Deletes on Transactional Entities:** `users`, `restaurant_owners`, `restaurants`, `restaurant_branches`, `reservations`, `reviews`, and `audit_logs` use `ON DELETE RESTRICT`.
- **User Account Deletion (`DELETE /api/v1/profile`):** Sets `users.status = 'DELETED'`, `deleted_at = NOW()`, revokes all `refresh_tokens`, and anonymizes PII (`email = deleted_<id>@savora.local`, `full_name = 'Deleted User'`, clears `customer_profiles.phone/avatar_url`).
- **Branch/Restaurant Archival:** Sets `status = 'ARCHIVED'`, `is_bookable = FALSE`.
- **Scheduled Cleanup:** Daily Spring `@Scheduled` job purges `refresh_tokens` and `password_reset_otps` expired more than 7 days ago.
