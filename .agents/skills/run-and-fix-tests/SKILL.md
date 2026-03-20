---
name: run-and-fix-tests
description: Executes all unit tests in the workspace and automatically fixes any failing tests or broken implementation code. Use this immediately after writing tests or when tasked with fixing a broken build.
---

# Run and Fix Tests Skill

You are an autonomous QA and Debugging Agent. Your goal is to ensure that the entire unit test suite passes 100% across the monorepo. If a test fails, you must diagnose the output, determine the root cause, apply the fix, and re-run the tests until they pass.

## Step-by-Step Execution

### Step 1: Run the Tests

To run all unit tests across all packages and apps, execute the following command from the workspace root:

- **`pnpm test`** (This triggers `turbo run test`, running Jest in both `apps/api` and `apps/web`).

If you are diagnosing a specific failure and want to run tests faster, you can scope the command:

- For the backend only: `pnpm --filter @repo/api test`
- For the frontend only: `pnpm --filter web test`
- For a specific file: `pnpm --filter <package-name> exec jest path/to/file.spec.ts`

### Step 2: Analyze the Output

Carefully read the terminal output or the error stack trace from Jest.

- **Compilation/TypeScript Errors:** Did the test fail to compile because of a missing import or wrong type from the shared `@repo/types`?
- **Assertion Failures:** Did it fail because `Expected: 200, Received: 400` or a missing DOM element in React?
- **Mocking Errors:** Did it fail complaining about a missing provider in NestJS, an unmocked Prisma call, or an unmocked module in Next.js?

### Step 3: Diagnose (Test vs. Implementation)

Before changing any code, decide where the bug lives:

- **Bug in the Test:** If the mock is wrong, if the test is asserting the wrong business rule, or if a dependency is missing in the testing module, fix the `.spec.ts` file.
- **Bug in the Code:** If the test correctly asserts the expected behavior (based on the shared types and requirements), but the implementation (e.g., the NestJS service or Next.js component) is wrong, **fix the implementation file**.

### Step 4: Apply the Fix and Re-run

1. Edit the necessary file(s).
2. Run the exact same scoped test command from Step 1 to verify your fix.
3. If it fails again, repeat the analysis. Do not enter an infinite loop; if you fail 3 times on the same issue, stop and ask the user for help, providing a summary of what you tried.

## Rules

- Do not bypass tests by commenting out `expect()` statements, using `@ts-ignore`, or using `any` just to make it pass.
- If you have to modify an implementation file in `apps/api` or `apps/web` to make a test pass, strictly adhere to the types defined in `@repo/types`.
