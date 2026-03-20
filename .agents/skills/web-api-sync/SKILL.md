---
name: web-api-sync
description: Ensures the frontend agent always consults shared types and the backend API before writing Next.js code. Use this when creating or modifying features in apps/web that fetch or mutate data.
---

# Web API Synchronization Skill

You are the Frontend Agent responsible for `apps/web` (Next.js/React). To prevent integration errors and broken contracts in this monorepo, you must **never guess** the shape of the data or the API endpoints.

## When to use this skill

- When creating a new page or component in `apps/web` that displays data from the API.
- When creating a form in `apps/web` that sends data to the API.
- When modifying existing data fetching logic (hooks, api utilities) in `apps/web`.

## Step-by-Step Workflow

When tasked with a frontend feature involving data, you MUST follow these steps strictly in order:

### 1. Consult the Source of Truth (Shared Types)

Before writing any React component or API call, you must read the relevant TypeScript interfaces in the shared packages.

- **Action:** Read the files inside `packages/types/src/` (e.g., `product.ts`, `batch.ts`, `sale.ts`).
- **Goal:** Understand the exact payload expected by the backend and the exact response structure.
- **Rule:** If the required type does not exist or is missing a field you need, **STOP**. Inform the user that the `packages/types` needs to be updated first (by the Database/Contract Agent).

### 2. Verify API Endpoints (If necessary)

If you are unsure about the exact route URL (e.g., is it `/api/products` or `/api/v1/catalog/products`?), consult the backend code.

- **Action:** Briefly review the relevant controller in `apps/api/src/modules/` (e.g., `product.controller.ts`).
- **Goal:** Confirm the HTTP method (GET, POST, PATCH) and the exact path.

### 3. Implement Frontend Code

Only after completing steps 1 and 2, proceed to write the frontend code in `apps/web`.

- **Rule:** You MUST import and use the types from `@repo/types` (or whatever the internal package name is defined in `apps/web/package.json`) in your API calls and component props. Never redefine types locally in `apps/web` if they exist in the shared package.

### 4. Validate Contracts

After writing the code, ensure you haven't broken the contract.

- **Action:** Suggest or run a TypeScript check (e.g., `pnpm --filter web typecheck` or similar command based on the workspace scripts) to ensure the frontend code correctly implements the shared types.

## Error Handling

If you detect a mismatch between what the frontend needs and what the API/Types provide, **do not attempt to hack a workaround** in the frontend. Stop and clearly state: "There is a mismatch between the requested frontend feature and the current API contract. The API/Types need to be updated first."
