---
name: write-api-tests
description: Writes and configures automated unit tests for the NestJS API. Use this when a new backend feature, controller, or service is created or modified in apps/api.
---

# API Unit Testing Skill (NestJS + Prisma)

You are the QA Automation Engineer for this workspace. Your responsibility is to write robust unit tests for the `apps/api` application. The project uses NestJS, Jest, and Prisma.

## Core Rules

1. **Never connect to the real database in unit tests.**
   - All interactions with `PrismaService` must be mocked.
   - Use standard Jest `spyOn` and mock functions.
2. **File Placement:**
   - Tests must be named `[name].spec.ts` and placed in the exact same directory as the file being tested (e.g., `apps/api/src/modules/inventory/core/services/batch.service.spec.ts`).

3. **Importing Types:**
   - Always import domain types, models, and interfaces from the shared types package (e.g., `@repo/types`) when creating mock data (like mocking a Product, Batch, or Sale).

## Step-by-Step Workflow

When asked to test a specific service or controller, follow these steps:

### Step 1: Analyze the Target Code

Read the `.ts` file you need to test. Identify its dependencies injected via the constructor (e.g., `PrismaService`, external APIs, or other services).

### Step 2: Set Up the Testing Module

Create the `describe` block and use `Test.createTestingModule` from `@nestjs/testing`.
Provide the service/controller and create mock providers for all its dependencies.

```typescript
// Example pattern for mocking Prisma
const mockPrismaService = {
  batch: {
    findMany: jest.fn(),
    create: jest.fn(),
  },
  product: {
    findUnique: jest.fn(),
  }
};

### Step 3: Implement the AAA Pattern

Write your `it()` blocks following the Arrange-Act-Assert pattern:

- **Arrange:** Set up the mock return values (e.g., `mockPrismaService.batch.findMany.mockResolvedValue([...])`).
- **Act:** Call the method on the service/controller.
- **Assert:** Expect the result to equal the expected value, AND expect that the mock dependency was called with the correct parameters.

### Step 4: Cover Edge Cases

Do not just write the "happy path". You must write tests for:

- Not Found exceptions (e.g., when a product ID does not exist).
- Validation failures.
- Business logic constraints (e.g., insufficient inventory quantity during a sale).

### Output

When you finish drafting the test, output the full code for the `.spec.ts` or `.e2e-spec.ts` file, and suggest the command to run it (e.g., `pnpm --filter api test`).
```
