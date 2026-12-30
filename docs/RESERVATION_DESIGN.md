# SAVORA — Reservation & Concurrency Design

---

## 1. Reservation Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Customer books (verified & bookable branch)
    PENDING --> CONFIRMED : Owner confirms before expires_at
    PENDING --> DECLINED : Owner declines (releases capacity)
    PENDING --> CANCELLED : Customer cancels (releases capacity)
    PENDING --> EXPIRED : Deadline reached without response (releases capacity)
    CONFIRMED --> COMPLETED : Owner marks seated/done
    CONFIRMED --> CANCELLED : Customer or Owner cancels (releases capacity)
```

- **Capacity-Holding States:** `PENDING`, `CONFIRMED`.
- **Non-Holding Terminal States:** `CANCELLED`, `DECLINED`, `EXPIRED`, `COMPLETED`.

---

## 2. Verified Branch & Operating-Hours Gate (incl. Overnight Hours)
1. A branch **must** have `is_verified = true`, `is_bookable = true`, and `status = 'ACTIVE'` to accept reservations (`409 BRANCH_NOT_BOOKABLE` otherwise).
2. Requested `(reservation_date, reservation_time)` is validated in the branch's local `timezone` against `restaurant_operating_hours`:
   - Normal hours (`spans_midnight = false`, e.g., `11:00–23:00`): `time >= open_time && time < close_time`.
   - Overnight hours (`spans_midnight = true`, `close_time < open_time`, e.g., `18:00–02:00`): valid on `day_of_week` for `time >= open_time`, or on `day_of_week + 1` early morning for `time < close_time`.

---

## 3. Slot Capacity Management & Locking Strategy
1. **Slot Pre-Initialization:** When an owner sets operating hours and `seating_capacity`, SAVORA generates `table_slots` for a 30-day rolling window.
2. **On-Demand Fallback (`REQUIRES_NEW`):** If an open slot row does not yet exist at booking time, `SlotInitializerService` runs `INSERT IGNORE INTO table_slots (...)` in `Propagation.REQUIRES_NEW`.
3. **Pessimistic Row Lock (`PESSIMISTIC_WRITE`):** Inside the transactional booking service, Spring Data JPA acquires `SELECT ... FROM table_slots WHERE id = :slotId FOR UPDATE`.
4. **Atomic Capacity Check:** Verify `booked_capacity + party_size <= max_capacity`; if insufficient, throw `SlotFullException` (`409 SLOT_FULL`). Otherwise increment `booked_capacity += party_size` and insert `reservations` (`PENDING`) + `reservation_status_history`.
5. **Booking Code Generation:** Generate `SAV-XXXXXX` using `SecureRandom` Base32 crockford characters with collision-check retry (up to 3 attempts).

---

## 4. Strengthened Idempotency Handling (No Rollback-Only Trap)

Every `POST /api/v1/reservations` request **must** include an `Idempotency-Key` header (UUID v4).

1. **Payload Fingerprinting:** Compute `request_hash = SHA-256(branchId + "|" + date + "|" + time + "|" + partySize + "|" + normalize(specialRequests))`.
2. **Non-Transactional Orchestrator (`ReservationOrchestrator`):**
   - Step A: Read-only lookup by `(user_id, idempotency_key)`. If found and `request_hash` matches → return existing reservation (`200 OK`). If `request_hash` differs → throw `409 IDEMPOTENCY_CONFLICT`.
   - Step B: Delegate creation to `ReservationCreationTxService.create(...)` (`@Transactional(propagation = REQUIRES_NEW)`).
   - Step C: If two simultaneous requests race past Step A, the second `REQUIRES_NEW` transaction hits `UNIQUE(user_id, idempotency_key)` (`DataIntegrityViolationException`) and **rolls back cleanly in isolation** (releasing its slot lock without poisoning an outer Hibernate session). `ReservationOrchestrator` catches `DataIntegrityViolationException`, re-queries `(user_id, idempotency_key)`, verifies `request_hash`, and returns the winning reservation (`200 OK`) or `409 IDEMPOTENCY_CONFLICT`.

---

## 5. Pending Reservation Expiry & Concurrency-Safe Capacity Release

- **Owner Response Deadline (`expires_at`):**
  - When a `PENDING` reservation is created, `expires_at = MIN(created_at + 2 hours, slotLocalDateTime - 30 minutes)` (stored in UTC).
- **Scheduled Expiry Job:**
  - Every 5 minutes, `ReservationExpiryJob` queries `id`s where `status = 'PENDING' AND expires_at <= NOW()`.
  - Each reservation is processed individually inside its own `@Transactional` unit:
    1. Acquire `PESSIMISTIC_WRITE` lock on `reservations` (`SELECT ... FOR UPDATE`) and then on `table_slots` (`SELECT ... FOR UPDATE`).
    2. **Re-verify** `reservation.status == PENDING` inside the lock.
       - If an owner concurrently confirmed (`CONFIRMED`) or the customer cancelled (`CANCELLED`) milliseconds earlier, the expiry job skips it—guaranteeing capacity is **never** double-released.
    3. Otherwise, transition `PENDING → EXPIRED`, decrement `booked_capacity -= party_size`, append `reservation_status_history` (`changed_by = NULL`, `reason = 'Owner response deadline expired'`), and notify the customer.
- **Cancellation / Rejection:** Follows the exact same `PESSIMISTIC_WRITE` lock order (`reservations` → `table_slots`) and `PENDING`/`CONFIRMED` guard so concurrent confirm/cancel/expire requests serialize cleanly and release capacity **at most once**.

---

## 6. Timezone Handling
- `restaurant_branches.timezone` stores an IANA zone ID (e.g., `Asia/Kolkata`).
- `created_at`, `updated_at`, and `expires_at` are stored in **UTC**; `reservation_date` and `reservation_time` represent the **branch's local wall-clock date/time**.
- Lead-time and open-now checks convert `Instant.now()` via `ZoneId.of(branch.getTimezone())`.
