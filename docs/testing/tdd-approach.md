# TDD Approach

Test-Driven Development (TDD) is a practice where you write tests *before* the implementation. You follow a short cycle: write a failing test, make it pass with minimal code, then refactor. This chapter explains the red-green-refactor cycle, when to use TDD, and how to apply it in TypeScript with Vitest or Jest.

!!! abstract "The Red-Green-Refactor Mantra"
    Write a failing test (Red) → Make it pass with minimal code (Green) → Improve the code while tests stay green (Refactor). Repeat.

## What You Will Learn

- **TDD cycle** — red, green, refactor
- **Writing tests first** — how to design tests before implementation
- **Incremental implementation** — the smallest code that makes tests pass
- **Refactoring with confidence** — improving design while tests stay green
- **When TDD helps** — and when it may not

## Prerequisites

You should understand unit testing with Vitest or Jest from [Vitest](vitest.md) or [Jest](jest.md). Familiarity with the testing pyramid from [Testing Introduction](testing-introduction.md) is helpful.

---

## Concept: Test-Driven Development

### The "What"

**TDD** inverts the traditional order: instead of writing code and then testing it, you write a failing test first, then write the minimal code to make it pass, then refactor. The cycle repeats for each new behavior.

### The "Why"

Writing tests first forces you to think about the API and expected behavior before implementation. It reduces over-engineering, improves test coverage, and creates a safety net for refactoring. The discipline of "red-green-refactor" keeps changes small and focused.

---

## The Red-Green-Refactor Cycle

```
    RED                    GREEN                   REFACTOR
    ---                    ------                  ---------
Write a failing     →    Make it pass      →    Improve the code
test. Run it.            with minimal            while tests
                         code. Run tests.        stay green.
```

### Step 1: Red

Write a test that describes the desired behavior. Run it. It must **fail** because the implementation does not exist yet (or does not support the new behavior).

### Step 2: Green

Write the **smallest** amount of code that makes the test pass. Do not optimize or add extra features. The goal is to go from red to green quickly.

### Step 3: Refactor

With the test green, improve the code: remove duplication, clarify names, simplify logic. Run tests after each change. If anything breaks, fix it before continuing.

---

## Example: FizzBuzz

We will implement FizzBuzz using TDD. The rules:

- For numbers divisible by 3, return `"Fizz"`
- For numbers divisible by 5, return `"Buzz"`
- For numbers divisible by both 3 and 5, return `"FizzBuzz"`
- Otherwise, return the number as a string

### Red: First Test

=== "The Code"

    ```typescript
    // tests/fizzBuzz.test.ts
    import { describe, it, expect } from 'vitest';
    import { fizzBuzz } from '../src/fizzBuzz';

    describe('fizzBuzz', () => {
      it('returns "Fizz" for 3', () => {
        expect(fizzBuzz(3)).toBe('Fizz');
      });
    });
    ```

    ```typescript
    // src/fizzBuzz.ts
    export function fizzBuzz(n: number): string {
      return '';  // Stub: test will fail
    }
    ```

=== "The Explanation"

    - **Test first** — We write the test before any implementation.
    - **Stub returns `''`** — The test expects `'Fizz'`, so it fails.

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/fizzBuzz.test.ts
    #   ● fizzBuzz › returns "Fizz" for 3
    #     expect(received).toBe(expected)
    #     Expected: "Fizz"
    #     Received: ""
    ```

**Red.** The test fails as expected.

### Green: Make It Pass

=== "The Code"

    ```typescript
    // src/fizzBuzz.ts
    export function fizzBuzz(n: number): string {
      if (n % 3 === 0) return 'Fizz';
      return String(n);
    }
    ```

=== "The Explanation"

    - **Minimal code** — Smallest change to make the test pass.
    - **No extra features** — We add only what the test requires.

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/fizzBuzz.test.ts (1)
    #    ✓ fizzBuzz › returns "Fizz" for 3
    #
    #  Test Files  1 passed (1)
    #       Tests  1 passed (1)
    ```

**Green.** The test passes.

### Red: Second Test

=== "The Code"

    ```typescript
    it('returns "Buzz" for 5', () => {
      expect(fizzBuzz(5)).toBe('Buzz');
    });
    ```

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/fizzBuzz.test.ts
    #   ● fizzBuzz › returns "Buzz" for 5
    #     expect(received).toBe(expected)
    #     Expected: "Buzz"
    #     Received: "5"
    ```

**Red.** Fails because we return `"5"` instead of `"Buzz"`.

### Green: Make It Pass

=== "The Code"

    ```typescript
    export function fizzBuzz(n: number): string {
      if (n % 3 === 0) return 'Fizz';
      if (n % 5 === 0) return 'Buzz';
      return String(n);
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/fizzBuzz.test.ts (2)
    #    ✓ fizzBuzz › returns "Fizz" for 3
    #    ✓ fizzBuzz › returns "Buzz" for 5
    ```

**Green.** Both tests pass.

### Red: Third Test (FizzBuzz)

=== "The Code"

    ```typescript
    it('returns "FizzBuzz" for 15', () => {
      expect(fizzBuzz(15)).toBe('FizzBuzz');
    });
    ```

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/fizzBuzz.test.ts
    #   ● fizzBuzz › returns "FizzBuzz" for 15
    #     Expected: "FizzBuzz"
    #     Received: "Fizz"
    ```

**Red.** Fails because 15 is divisible by 3, so we return `"Fizz"` before checking 5.

### Green: Fix Order

=== "The Code"

    ```typescript
    export function fizzBuzz(n: number): string {
      if (n % 15 === 0) return 'FizzBuzz';
      if (n % 3 === 0) return 'Fizz';
      if (n % 5 === 0) return 'Buzz';
      return String(n);
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/fizzBuzz.test.ts (3)
    #    ✓ fizzBuzz › returns "Fizz" for 3
    #    ✓ fizzBuzz › returns "Buzz" for 5
    #    ✓ fizzBuzz › returns "FizzBuzz" for 15
    ```

**Green.** All tests pass.

### Refactor: Simplify

=== "The Code"

    ```typescript
    export function fizzBuzz(n: number): string {
      if (n % 15 === 0) return 'FizzBuzz';
      if (n % 3 === 0) return 'Fizz';
      if (n % 5 === 0) return 'Buzz';
      return String(n);
    }
    ```

=== "The Explanation"

    The logic is already clear. We could extract constants or combine checks, but the current code is readable. **Refactor** is minimal here.

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/fizzBuzz.test.ts (3)
    #  Test Files  1 passed (1)
    #       Tests  3 passed (3)
    ```

Tests still pass after refactoring.

---

## Example: Price Calculator

A more realistic example: a function that calculates a price with tax and optional discount.

### Red: First Test

=== "The Code"

    ```typescript
    // tests/priceCalculator.test.ts
    import { describe, it, expect } from 'vitest';
    import { calculatePrice } from '../src/priceCalculator';

    describe('calculatePrice', () => {
      it('returns base price when no tax or discount', () => {
        expect(calculatePrice(100)).toBe(100);
      });
    });
    ```

    ```typescript
    // src/priceCalculator.ts
    export function calculatePrice(base: number): number {
      return 0;  // Stub
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/priceCalculator.test.ts
    #   ● calculatePrice › returns base price when no tax or discount
    #     Expected: 100
    #     Received: 0
    ```

**Red.**

### Green

=== "The Code"

    ```typescript
    export function calculatePrice(base: number): number {
      return base;
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/priceCalculator.test.ts (1)
    ```

**Green.**

### Red: Add Tax

=== "The Code"

    ```typescript
    it('adds tax when taxRate provided', () => {
      expect(calculatePrice(100, { taxRate: 0.1 })).toBe(110);
    });
    ```

    ```typescript
    // src/priceCalculator.ts — extend signature, keep stub
    export function calculatePrice(base: number, options?: { taxRate?: number }): number {
      return base;
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/priceCalculator.test.ts
    #   ● calculatePrice › adds tax when taxRate provided
    #     Expected: 110
    #     Received: 100
    ```

**Red.**

### Green

=== "The Code"

    ```typescript
    export function calculatePrice(base: number, options?: { taxRate?: number }): number {
      const taxRate = options?.taxRate ?? 0;
      return base * (1 + taxRate);
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/priceCalculator.test.ts (2)
    #    ✓ calculatePrice › returns base price when no tax or discount
    #    ✓ calculatePrice › adds tax when taxRate provided
    ```

**Green.** Both tests pass.

### Red: Add Discount

=== "The Code"

    ```typescript
    it('applies discount before tax', () => {
      expect(calculatePrice(100, { taxRate: 0.1, discount: 10 })).toBe(99);
    });
    ```

    Calculation: (100 - 10) * 1.1 = 99.

=== "The Terminal Output"

    ```bash
    npm test
    # FAIL  tests/priceCalculator.test.ts
    #   ● calculatePrice › applies discount before tax
    #     Expected: 99
    #     Received: 110
    ```

**Red.**

### Green

=== "The Code"

    ```typescript
    export function calculatePrice(
      base: number,
      options?: { taxRate?: number; discount?: number }
    ): number {
      const taxRate = options?.taxRate ?? 0;
      const discount = options?.discount ?? 0;
      const afterDiscount = base - discount;
      return Math.round(afterDiscount * (1 + taxRate) * 100) / 100;
    }
    ```

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/priceCalculator.test.ts (3)
    ```

**Green.**

### Refactor: Clarify

=== "The Code"

    ```typescript
    export function calculatePrice(
      base: number,
      options?: { taxRate?: number; discount?: number }
    ): number {
      const { taxRate = 0, discount = 0 } = options ?? {};
      const subtotal = Math.max(0, base - discount);
      return Math.round(subtotal * (1 + taxRate) * 100) / 100;
    }
    ```

=== "The Explanation"

    - **Destructuring** — `const { taxRate = 0, discount = 0 } = options ?? {}` — clearer defaults.
    - **`Math.max(0, base - discount)`** — Prevents negative subtotal if discount exceeds base.

=== "The Terminal Output"

    ```bash
    npm test
    #  ✓ tests/priceCalculator.test.ts (3)
    ```

**Green.** Refactoring complete. Add a test for negative discount if needed.

---

## TDD and Design

### Tests Drive the API

Because you write the test first, you design the *usage* before the implementation. You often see:

- Simpler interfaces: the test is a client, so you avoid unnecessary parameters
- Better naming: you write `calculatePrice(100, { taxRate: 0.1 })` and see immediately if it reads well
- Clearer dependencies: if the test is hard to write, the design may need improvement

### Test List

Before writing code, keep a short list of test cases:

1. Base case: no options
2. With tax
3. With discount
4. With tax and discount
5. Edge case: discount larger than base

Work through the list one by one. Add new items as you discover them.

---

## When TDD Helps

| Situation | TDD Benefit |
|-----------|-------------|
| **Algorithmic logic** | Clear specs; tests document behavior |
| **Bug fix** | Write failing test that reproduces bug; fix; test prevents regression |
| **API design** | Test-first usage clarifies the design |
| **Refactoring** | Tests allow safe structural changes |
| **Learning** | Tests enforce understanding of requirements |

### When TDD May Be Less Useful

| Situation | Consideration |
|-----------|---------------|
| **Exploratory code** | Prototyping may not have clear specs yet |
| **UI layout** | Visual tests are different; TDD often applies to logic |
| **Trivial code** | One-liners may not need a test-first approach |
| **Legacy code** | Add tests around existing code first; then introduce TDD for new features |

!!! tip "Pragmatic TDD"
    TDD is a tool, not a religion. Use it for logic-heavy code, bug fixes, and when the requirements are clear. When exploring or prototyping, write tests soon after or alongside the code.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **Red-Green-Refactor** | Write failing test → make it pass → refactor |
| **Test first** | Design the API through the test |
| **Minimal implementation** | Smallest code to pass; avoid over-engineering |
| **Refactor with safety** | Tests catch regressions during refactoring |
| **Test list** | Plan test cases before coding |
| **When to use** | Algorithmic logic, bug fixes, API design, refactoring |

TDD encourages small steps, clear specifications, and confident refactoring. Start with pure functions and simple modules; as you get comfortable, apply it to more complex code.
