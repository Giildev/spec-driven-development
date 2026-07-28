# Feature: [Feature Name]

**Branch:** `feat/[descriptive-name]`
**Status:** Draft / In Review / Approved / In Progress / Completed

---

## 1. Objective

[1-2 sentences. What is being built and why it matters to the user or the business.]

---

## 2. Out of Scope

Explicit list of what will **NOT** be built in this plan.

- [ ] [E.g., "Do not build the admin bulk-reassign view, only single-reservation actions"]
- [ ] [E.g., "Do not add recurring reservations in this iteration"]
- [ ] [E.g., "Do not integrate with the notification system in this step — just the DB and API"]

---

## 3. Data Contract

### DB Model (Prisma)

```prisma
// Paste or define the relevant Prisma model
model ModelName {
  id          String   @id @default(cuid())
  clientId    String
  // ...
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}
```

### API Request / Response

```typescript
// POST /api/endpoint — Request body
interface CreateXxxDto {
  field1: string;
  field2: number;
}

// Successful response (follows ApiResponse<T> format)
interface XxxResponse {
  id: string;
  field1: string;
  field2: number;
  createdAt: string;
}
```

---

## 4. Acceptance Criteria (Definition of Done)

- [ ] [E.g., "GET /api/reservations returns 200 and a paginated array for the authenticated client"]
- [ ] [E.g., "The component shows a skeleton loader while loading"]
- [ ] [E.g., "If the API fails, error message X is shown with a retry button"]
- [ ] [E.g., "All return types are fully typed in TypeScript (no `any`)"]
- [ ] [E.g., "Queries are filtered by `clientId` — never returns another client's data"]
- [ ] [E.g., "Availability is re-checked inside the write transaction, not before it"]

---

## EXECUTION PROMPT (For the Agent)

> **Instructions for the agent:** Read this section completely before writing a single line of code.

### Read this before doing anything

1. Domain `CONTEXT.md` — read the one matching your work area (client-facing / admin / API routes).
2. `prisma/schema.prisma` — current database structure (NEVER guess).
3. `.ai/decisions.log` — technical decisions already made (do not question them).
4. `.ai/architecture.md` — if the feature touches multiple layers or the state machine.

### Your work

Execute the steps in order. Mark each one with `[x]` when completed.

1. [ ] [Step 1 — E.g., "Add the Prisma model to schema.prisma and generate the migration"]
2. [ ] [Step 2 — E.g., "Create the API Route at src/app/api/[module]/route.ts with Zod validation and auth guard"]
3. [ ] [Step 3 — E.g., "Create the data-fetching hook in src/hooks/use-[feature].ts"]
4. [ ] [Step 4 — E.g., "Build the UI component in src/components/[zone]/[component].tsx"]
5. [ ] [Step 5 — E.g., "Wire the component into the page at src/app/[zone]/[page]/page.tsx"]
6. [ ] Run `type-check` and fix all TypeScript errors
7. [ ] Run `lint` and fix all warnings
8. [ ] Update the relevant domain `CONTEXT.md` with any new routes, endpoints, or DB models added
9. [ ] Verify that all **Acceptance Criteria** above are met and mark them with `[x]`

### Rules specific to this plan

- NEVER guess the DB structure — read `prisma/schema.prisma` first
- NEVER query without filtering by `clientId` (CLIENT) or checking `role === 'ADMIN'`
- NEVER write a reservation without re-checking availability inside the same transaction
- [Add any additional restriction specific to this feature]
- If you find something ambiguous, **STOP and ask** before inventing
