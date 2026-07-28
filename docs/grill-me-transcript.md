# Phase 1 example — "Grill Me" (Alignment Interview)

A lightly edited transcript of a real Phase 1 session, on the synthetic reservation-system domain,
for the feature that became [`plans/01-cancel-reservation.md`](../plans/01-cancel-reservation.md).
This is what happens *before* a single line of the plan gets written.

The agent has already read `CLAUDE.md`, `.ai/architecture.md`, `.ai/decisions.log` and the spec
template. Its job here is to interview, not to plan or code.

---

**Agent:**
Before I draft anything, I have questions. I'm not going to propose an implementation yet.

1. When a client cancels a `PENDING` reservation versus a `CONFIRMED` one — is the business rule
   the same for both, or does `CONFIRMED` need something extra (e.g. a cancellation fee, a shorter
   allowed window)?

2. If a reservation already has `checkedInAt` set, should cancellation be rejected outright, or
   allowed with a different downstream effect (e.g. marking it as a "no-show refund case" instead of
   a normal cancel)?

3. Does cancelling need to be idempotent? I.e. if the client double-clicks and two cancel requests
   land, is a "you already cancelled this" response acceptable, or does the second request need to
   look identical to a successful one?

4. Should the API distinguish "this reservation doesn't exist" from "this reservation exists but
   isn't yours"? Returning different codes for those two cases can leak whether an ID is valid to
   someone probing IDs that aren't theirs.

5. Does releasing the slot need to happen synchronously in the same request, or is "eventually
   consistent within a few seconds" acceptable? This changes whether availability-checking code
   needs to account for a race window right after a cancel.

6. Is there a reason a client would need to cancel and immediately re-book the identical slot in
   one action, or are those always two separate user actions?

**Human:**
1. Same rule for both for now — no fee, no shortened window. Product might ask for a cancellation
   window later, but not in this iteration.

2. Reject outright. No-shows are handled by a completely different process today; don't conflate it
   with cancellation.

3. It should be safe to double-click. Second request shouldn't 500 or double-release capacity.

4. Don't leak it — same error either way from the outside, `RESERVATION_NOT_FOUND`, whether it
   doesn't exist or belongs to someone else.

5. Synchronous. Availability checks already happen inside a transaction per the 2026-06-14 decision
   log entry — cancellation should release the slot inside that same guarantee, not async.

6. Two separate actions. Don't build a combined "rebook" endpoint in this plan.

**Agent:**
Understood. A few follow-ups based on those answers:

- Since #4 says both "not found" and "not yours" return the same code, should that also apply to
  the *cancel* action, or only to *reads*? A client attempting to cancel someone else's reservation
  ID is a slightly different signal than just viewing one.

- On #3 — "safe to double-click" — do you want the second request to return success (idempotent
  200) or a distinguishable "already cancelled" error that the frontend just treats as a no-op?
  Those have different implications for the acceptance criteria and for how the frontend should
  interpret a non-200 that isn't actually a failure.

**Human:**
Same code either way, cancel included — don't create a special case just because it's a write
instead of a read, that's exactly the kind of inconsistency that gets copy-pasted wrong later.

For the double-click case: distinguishable error (`INVALID_TRANSITION`), not a fake success. The
frontend already needs to handle `INVALID_TRANSITION` for the checked-in case, so it can reuse the
same handling — no new UI state needed.

**Agent:**
That's everything I need. Locking these into the plan:

- `RESERVATION_NOT_FOUND` covers both "doesn't exist" and "belongs to someone else," for both reads
  and the cancel action.
- Checked-in reservations reject cancellation outright — no no-show branch here.
- A second cancel attempt on an already-cancelled reservation returns `INVALID_TRANSITION`, not a
  fake success — same code the frontend already handles for the checked-in case.
- Slot release is synchronous, inside the same transaction as the status write.
- No rebook-in-one-action endpoint in this plan.

Moving to Phase 3 — writing the spec now.

---

**Why this matters:** every one of those answers became either an explicit line in the plan's
Acceptance Criteria or a line in "Out of Scope." None of it was guessed. The plan that came out the
other end of this conversation is the one in
[`plans/01-cancel-reservation.md`](../plans/01-cancel-reservation.md) — and by the time execution
started, there was nothing left to improvise.
