# Feature: Client-Initiated Reservation Cancellation

**Branch:** `feat/cancel-reservation`
**Status:** Completed

---

## 1. Objective

Let an authenticated client cancel their own `PENDING` or `CONFIRMED` reservation from the client
portal. Cancelling releases the slot back to availability immediately and is rejected if the
reservation has already been checked in.

---

## 2. Out of Scope

- [ ] Do not build admin-initiated cancellation in this plan — that's a separate flow with its own
      audit-logging requirement (admins can cancel on a client's behalf, but that needs a reason
      field this plan doesn't have).
- [ ] Do not add a cancellation-reason field for clients — out of scope until product asks for it.
- [ ] Do not trigger any notification (email/SMS) on cancellation — that's owned by a separate
      notifications plan.
- [ ] Do not add a cancellation window/fee policy (e.g. "no free cancellation within 2 hours") — a
      future plan if the business asks for it.

---

## 3. Data Contract

### DB Model (Prisma) — no schema change

No new fields. `Reservation.status` already supports `CANCELLED` as defined in
`.ai/architecture.md`. This plan only adds the transition function and the route that calls it.

```prisma
model Reservation {
  id          String            @id @default(cuid())
  clientId    String
  resourceId  String
  slotStart   DateTime
  slotEnd     DateTime
  status      ReservationStatus @default(PENDING)
  checkedInAt DateTime?
  createdAt   DateTime          @default(now())
  updatedAt   DateTime          @updatedAt
}

enum ReservationStatus {
  PENDING
  CONFIRMED
  CANCELLED
  COMPLETED
}
```

### API Request / Response

```typescript
// POST /api/reservations/[id]/cancel — no request body

// Successful response (ApiResponse<T>)
interface CancelReservationResponse {
  id: string;
  status: "CANCELLED";
  updatedAt: string;
}

// Error cases (ApiResponse<T> with error.code set, no data)
// - RESERVATION_NOT_FOUND   (404) — id doesn't exist, or doesn't belong to this client
// - FORBIDDEN_NOT_OWNER     (403) — belongs to a different client
// - INVALID_TRANSITION      (409) — already CANCELLED or COMPLETED (has checkedInAt set)
```

---

## 4. Acceptance Criteria (Definition of Done)

- [x] `POST /api/reservations/[id]/cancel` sets status to `CANCELLED` for a `PENDING` or
      `CONFIRMED` reservation owned by the authenticated client.
- [x] The query resolving the reservation filters by `clientId` from the session — a client can
      never cancel another client's reservation, and the API returns `RESERVATION_NOT_FOUND` (not
      `FORBIDDEN`) in that case, so as not to leak whether the ID exists at all.
- [x] Attempting to cancel a reservation that already has `checkedInAt` set returns
      `INVALID_TRANSITION` with a 409 and does not modify the record.
- [x] Attempting to cancel an already-`CANCELLED` reservation is idempotent-safe: returns
      `INVALID_TRANSITION`, does not error the whole request pipeline, does not double-release
      capacity.
- [x] Cancelling releases the slot immediately — a subsequent availability check for that
      resource/time no longer counts this reservation.
- [x] The cancel button in the client UI is disabled (not hidden) with a tooltip once a reservation
      is checked in, but the **server-side check is the real guarantee**, not the disabled button.
- [x] All return types are fully typed in TypeScript, no `any`.

---

## EXECUTION PROMPT (For the Agent)

> **Instructions for the agent:** Read this section completely before writing a single line of code.

### Read this before doing anything

1. `src/app/portal/CONTEXT.md` — client portal conventions.
2. `prisma/schema.prisma` — current database structure.
3. `.ai/decisions.log` — read the 2026-06-02 and 2026-05-08 entries specifically; this plan builds
   directly on both.
4. `.ai/architecture.md` — the reservation state machine and the data-isolation model.

### Your work

1. [x] Add the `cancelReservation(clientId, reservationId)` transition function in
       `src/lib/reservations/transitions.ts`. It re-fetches the reservation scoped to `clientId`,
       checks `checkedInAt` and current `status`, and either writes `CANCELLED` or returns the
       appropriate error code — no route-level logic duplicates this check.
2. [x] Create `POST /api/reservations/[id]/cancel/route.ts` — auth guard resolves the session client,
       calls the transition function, maps its result to the `ApiResponse<T>` shape and HTTP status.
3. [x] Add the `useCancelReservation` mutation hook in `src/hooks/use-cancel-reservation.ts` —
       optimistic UI update on success, rollback on `INVALID_TRANSITION`/`RESERVATION_NOT_FOUND`.
4. [x] Wire the cancel button into `src/components/portal/reservation-card.tsx`; disabled state
       driven by `checkedInAt` and `status`, with a tooltip explaining why when disabled.
5. [x] Run `type-check` — clean.
6. [x] Run `lint` — clean.
7. [x] Updated `src/app/portal/CONTEXT.md` with the new route and the transition function location.
8. [x] Verified all Acceptance Criteria above, including the concurrent-idempotency case, with a
       test that fires two cancel requests back to back and asserts only one succeeds meaningfully
       and neither corrupts state.

### Rules specific to this plan

- NEVER trust a client-supplied `clientId` — always resolve it from the session.
- NEVER let the route handler write `status` directly — it must go through
  `cancelReservation()`, so the checked-in guard can never be bypassed by a future route that
  forgets to add it.
- If a future plan adds admin-initiated cancellation, it must **not** reuse this transition function
  as-is — admin cancellation needs an audit `reason` and an actor ID that this function doesn't
  carry. Write a new function; don't overload this one with an `isAdmin` flag.
