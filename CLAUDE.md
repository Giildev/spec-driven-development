# Project Rules — Reservation System (example domain)

> This file is what an agent reads first, in any real project using this workflow. This version is
> generalised for a synthetic reservation-system domain, to demonstrate the shape of the rules
> without exposing a real client's product. See the repo [README](README.md) for the method itself.

## The one rule

**No code is written without a plan file in `plans/` that authorises it.** This applies equally to
a human writing code by hand and to an agent generating it. If the plan doesn't cover it, stop and
write the plan first — don't improvise around it.

## Before doing anything

1. Read `.ai/architecture.md` — data flows and the reservation state machine.
2. Read `prisma/schema.prisma` (or your project's equivalent) — never guess the data model.
3. Read `.ai/decisions.log` — decisions already made. Not open for debate unless the team reopens
   one explicitly.
4. Read the relevant plan in `plans/` for the feature you're touching.

## Non-negotiable rules for this domain

- **Data isolation.** A `CLIENT` can only ever read or write their own reservations. Every query
  filters by the authenticated client's ID — never trust a client-supplied ID in the request body.
  An `ADMIN` can see all reservations but every admin action is logged with who did what and when.
- **State machine is authoritative.** A reservation only moves through the states defined in
  `.ai/architecture.md`. No code path may set a status directly without going through the transition
  function — that function is where the business rules (e.g. "cannot cancel after check-in") live.
- **Double-booking is a hard constraint, not a UX nicety.** Any code that creates or modifies a
  reservation must re-check slot availability inside the same transaction that writes it, not before
  it as a separate step. Two requests racing for the same slot is the scenario this exists to catch.
- **Never guess the schema.** If a plan requires a field that doesn't exist yet, that's a schema
  change that belongs in the plan's Data Contract section — it doesn't get invented mid-implementation.
- If something is ambiguous and the plan doesn't resolve it: **stop and ask.** Don't guess, and don't
  silently pick the option that seems simplest to implement.

## Style

- TypeScript, strict mode, no `any`.
- API responses follow the shared `ApiResponse<T>` shape (see `.ai/architecture.md`).
- Every mutation is validated with a schema (e.g. Zod) before it touches the database.
