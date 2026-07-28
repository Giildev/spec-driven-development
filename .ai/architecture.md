# Architecture — Reservation System (example domain)

## What this system does

Clients book time-slotted reservations against a limited resource (e.g. tables, rooms, appointment
slots). Admins manage capacity, view all reservations, and can cancel or reassign on a client's
behalf. This document exists so neither a human nor an agent has to reconstruct the data flow or
state machine from reading scattered code.

## Reservation state machine

```
PENDING ──confirm──> CONFIRMED ──check-in──> COMPLETED
   │                     │
   │                cancel (client or admin)
   │                     │
   └──cancel───────> CANCELLED
```

- `PENDING` — created, awaiting confirmation (payment, or admin approval, depending on resource type).
- `CONFIRMED` — slot is locked. Counts against capacity for double-booking checks.
- `CANCELLED` — terminal. Slot is released back to availability immediately.
- `COMPLETED` — terminal. Set only by the check-in flow, never manually.

**Rule:** `CANCELLED` and `COMPLETED` are terminal. No transition function allows leaving them. A
"reactivate a cancelled reservation" request is always a **new** reservation, never a state change
on the old one — this preserves the audit trail of what was actually cancelled and when.

## Data isolation model

| Role | Can read | Can write |
|---|---|---|
| `CLIENT` | Only their own reservations | Only their own reservations, and only through the transition functions below |
| `ADMIN` | All reservations | All reservations; every write is attributed and logged |

Every API route that touches a reservation resolves the acting user's role and ID from the session
first, and filters at the query level — never by trusting an ID in the request body or URL.

## Double-booking prevention

Availability is checked **inside** the same database transaction that writes the reservation, not
as a separate read beforehand. Two concurrent requests for the same slot must not both succeed. The
transition function that creates or confirms a reservation:

1. Opens a transaction.
2. Re-reads current confirmed reservations for that resource/slot.
3. If capacity would be exceeded, aborts and returns a conflict — the client sees "this slot was
   just taken" rather than a silent double-booking.
4. Otherwise writes the reservation and commits.

## API response shape

```typescript
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: { code: string; message: string };
}
```

Every route returns this shape. Error codes are stable strings (`SLOT_UNAVAILABLE`,
`RESERVATION_NOT_FOUND`, `FORBIDDEN_NOT_OWNER`, `INVALID_TRANSITION`), not just HTTP status codes,
so the frontend can branch on them without parsing message text.

## Where to look for what

| Concern | File |
|---|---|
| Data model | `prisma/schema.prisma` |
| State transitions | `src/lib/reservations/transitions.ts` |
| Availability check | `src/lib/reservations/availability.ts` |
| API routes | `src/app/api/reservations/**` |
| Decisions already made | `.ai/decisions.log` |
