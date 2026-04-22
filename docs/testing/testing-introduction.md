# Testing Introduction

Testing is the practice of verifying that your code behaves as intended. In TypeScript projects, tests catch bugs early, document behavior, and enable confident refactoring. This chapter establishes the philosophy, vocabulary, and structure you need before diving into specific tools.

## What You Will Learn

- **Testing philosophy** — why we test and what makes tests valuable
- **Types of tests** — unit, integration, and end-to-end (E2E)
- **The test pyramid** — how to balance speed, coverage, and confidence
- **Test characteristics** — fast, isolated, repeatable, self-verifying
- **Choosing the right test type** — when to use each layer

## Prerequisites

You should understand TypeScript basics: functions, classes, and modules. Familiarity with npm or pnpm is assumed. No prior testing experience is required.

---

## Concept: Why We Test

### The "What"

**Testing** means writing code that runs your application code and checks that it produces the expected results. Tests are executable specifications: they describe what the system should do and fail when it does not.

### The "Why"

Without tests, you rely on manual checks and hope that changes do not break existing behavior. Tests give you:

- **Regression protection** — changes that break existing behavior are caught immediately
- **Living documentation** — tests show how code is meant to be used
- **Refactoring confidence** — you can change implementation without changing behavior
- **Design feedback** — code that is hard to test often signals design problems

!!! note "Tests as Documentation"
    Well-named tests describe behavior in plain language. A test named `calculateTax_returnsRoundedValue_whenGivenDecimalPrice` tells you more than a comment.

---

## Types of Tests

### Unit Tests

**Unit tests** exercise a single function, class, or module in isolation. Dependencies are mocked or stubbed so the test focuses on one unit of behavior.

| Aspect | Description |
|--------|-------------|
| **Scope** | One function, class, or small module |
| **Speed** | Milliseconds per test |
| **Dependencies** | Mocked or stubbed |
| **Purpose** | Verify logic in isolation |

### Integration Tests

**Integration tests** verify that multiple components work together correctly. They may use real databases, APIs, or file systems instead of mocks.

| Aspect | Description |
|--------|-------------|
| **Scope** | Multiple modules, services, or subsystems |
| **Speed** | Seconds per test |
| **Dependencies** | Real or test doubles |
| **Purpose** | Verify components integrate correctly |

### End-to-End (E2E) Tests

**E2E tests** simulate real user behavior in a browser or CLI. They exercise the full stack from UI to backend.

| Aspect | Description |
|--------|-------------|
| **Scope** | Entire application |
| **Speed** | Seconds to minutes per test |
| **Dependencies** | Real browser, server, database |
| **Purpose** | Verify critical user flows work |

---

## The Test Pyramid

The **test pyramid** is a model for balancing test types. The idea: many fast unit tests at the base, fewer integration tests in the middle, and a small number of slow E2E tests at the top.

```
        /\
       /  \     E2E (few, slow, high confidence)
      /----\
     /      \   Integration (some, medium speed)
    /--------\
   /          \ Unit (many, fast, narrow scope)
  /____________\
```

!!! abstract "Pyramid Rationale"
    Unit tests are cheap to write and run. E2E tests are expensive but catch integration bugs. The pyramid keeps most tests fast while still covering critical paths end-to-end.

### The Code: A Simple Unit Test

Here is a minimal unit test for a pure function. No framework yet—just the idea. You can run this with `npx tsx` to see it pass.

!!! abstract "Conceptual Example"
    This example uses manual assertions instead of a test framework. It demonstrates the *idea* of unit testing. Real projects use Vitest or Jest for better failure messages and tooling.

=== "The Code"

    ```typescript
    // src/calculator.ts
    export function add(a: number, b: number): number {
      return a + b;
    }

    export function divide(a: number, b: number): number {
      if (b === 0) throw new Error('Division by zero');
      return a / b;
    }
    ```

    ```typescript
    // tests/calculator.test.ts (conceptual—no framework)
    import { add, divide } from '../src/calculator';

    // Manual assertions
    if (add(2, 3) !== 5) throw new Error('add(2, 3) should be 5');
    if (add(-1, 1) !== 0) throw new Error('add(-1, 1) should be 0');

    if (divide(10, 2) !== 5) throw new Error('divide(10, 2) should be 5');
    try {
      divide(1, 0);
      throw new Error('divide by zero should throw');
    } catch (e) {
      if (!(e instanceof Error) || e.message !== 'Division by zero') throw e;
    }

    console.log('All tests passed');
    ```

=== "The Explanation"

    - **`add(2, 3) !== 5`** — Direct assertion. A test framework would provide `expect(add(2, 3)).toBe(5)` for clearer failure messages.
    - **`divide(1, 0)`** — We expect an exception. The test verifies both that an error is thrown and that its message is correct.
    - **Pure functions** — No side effects, no mocks. Unit tests for such code are straightforward.

=== "The Terminal Output"

    ```bash
    All tests passed
    ```

---

## Test Characteristics: FIRST

Good tests follow the **FIRST** principles:

| Principle | Meaning |
|-----------|---------|
| **F**ast | Run in milliseconds. Slow tests discourage frequent runs. |
| **I**solated | No shared state. Each test can run in any order. |
| **R**epeatable | Same result every run. No flakiness from time, network, or randomness. |
| **S**elf-verifying | Pass or fail clearly. No manual inspection. |
| **T**imely | Written close to the code they test. |

!!! danger "Avoid Flaky Tests"
    A test that passes sometimes and fails other times (e.g., due to timing or random data) erodes trust. Fix or remove flaky tests; they are worse than no tests.

---

## Choosing the Right Test Type

| Scenario | Recommended Type | Reason |
|----------|------------------|--------|
| Pure function (e.g., formatter, validator) | Unit | Fast, no mocks needed |
| Class with dependencies | Unit + mocks | Isolate logic from dependencies |
| API route handler | Integration | Verify HTTP + DB + auth together |
| Database queries | Integration | Real DB or test container |
| Full user flow (login → checkout) | E2E | Catch UI + backend integration bugs |
| Third-party API client | Integration + mock | Test with recorded responses |

---

## The Code: Test Pyramid in Practice

A small project structure illustrating where each test type lives. The code below is **runnable** with Vitest: create the files and run `npm test`.

=== "The Code"

    ```
    my-app/
    ├── src/
    │   ├── services/
    │   │   ├── priceCalculator.ts    # Unit-tested
    │   │   └── orderService.ts       # Unit + integration
    │   ├── api/
    │   │   └── routes.ts             # Integration-tested
    │   └── app.ts
    ├── tests/
    │   ├── unit/
    │   │   ├── priceCalculator.test.ts
    │   │   └── orderService.test.ts
    │   ├── integration/
    │   │   ├── api.routes.test.ts
    │   │   └── orderService.integration.test.ts
    │   └── e2e/
    │       └── checkout.spec.ts
    └── package.json
    ```

    ```typescript
    // src/services/priceCalculator.ts
    export function calculateNetPrice(gross: number, taxRate: number): number {
      return Math.round((gross / (1 + taxRate)) * 100) / 100;
    }

    export function calculateGrossPrice(net: number, taxRate: number): number {
      return Math.round(net * (1 + taxRate) * 100) / 100;
    }
    ```

    ```typescript
    // tests/unit/priceCalculator.test.ts
    import { describe, it, expect } from 'vitest';
    import { calculateNetPrice, calculateGrossPrice } from '../../src/services/priceCalculator';

    describe('calculateNetPrice', () => {
      it('extracts net from gross with 19% tax', () => {
        expect(calculateNetPrice(119, 0.19)).toBe(100);
      });

      it('rounds to two decimal places', () => {
        expect(calculateNetPrice(11.91, 0.19)).toBe(10.01);
      });
    });

    describe('calculateGrossPrice', () => {
      it('adds 19% tax to net price', () => {
        expect(calculateGrossPrice(100, 0.19)).toBe(119);
      });
    });
    ```

=== "The Explanation"

    - **`describe`** — Groups related tests. Output: "calculateNetPrice > extracts net from gross..."
    - **`it`** — Single test case. Name describes the scenario.
    - **`expect(...).toBe(...)`** — Assertion. Fails with a diff if values differ.
    - **No mocks** — Pure functions need none. This is the base of the pyramid.

=== "The Terminal Output"

    ```bash
     ✓ tests/unit/priceCalculator.test.ts (3)
       ✓ calculateNetPrice (2)
         ✓ extracts net from gross with 19% tax
         ✓ rounds to two decimal places
       ✓ calculateGrossPrice (1)
         ✓ adds 19% tax to net price

     Test Files  1 passed (1)
          Tests  3 passed (3)
    ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **Why test** | Regression protection, documentation, refactoring confidence |
| **Unit tests** | One unit, mocked deps, fast, many |
| **Integration tests** | Multiple components, real deps, fewer |
| **E2E tests** | Full app, real browser, few, slow |
| **Test pyramid** | Many unit, some integration, few E2E |
| **FIRST** | Fast, Isolated, Repeatable, Self-verifying, Timely |

Testing is an investment. Start with unit tests for core logic, add integration tests for critical paths, and use E2E sparingly for the most important user flows. The next chapters cover Vitest, Jest, integration testing, E2E tools, and TDD in detail.
