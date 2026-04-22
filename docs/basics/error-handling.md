# Error Handling

Error handling in TypeScript combines JavaScript's `try/catch` with type-safe patterns. Custom error classes, Result types, and error boundaries let you model failures explicitly and recover gracefully.

## Overview

Errors can come from many sources: invalid input, network failures, file system issues. Throwing and catching is the primary mechanism, but untyped `catch` blocks and scattered error checks lead to bugs. This chapter covers structured error handling: custom errors, Result types for explicit success/failure, and error boundaries for isolating failures.

## What You Will Learn

- **try/catch** — Catching and rethrowing; typed error narrowing
- **Custom errors** — Extending `Error` with domain-specific classes
- **Result types** — Explicit `Ok | Err` instead of exceptions
- **Error boundaries** — Isolating failures in async flows and UI

## Prerequisites

You should understand TypeScript unions, classes, and async/await. Familiarity with `unknown` and type narrowing is assumed.

---

## try/catch and Typed Errors

### Concept (The "What")

`try/catch` catches thrown values. In strict mode, the caught value is `unknown`—you must narrow it before use. `throw` accepts any value, but `Error` instances are conventional and provide useful properties (`message`, `stack`, `cause`).

### Context (The "Why")

Untyped `catch (e: any)` bypasses type safety. Using `unknown` and narrowing with `instanceof` or type predicates ensures you only access properties that exist. Rethrowing with `throw` preserves the stack trace.

=== "The Code"

    ```typescript
    // error-try-catch.ts
    function parseJson<T>(input: string): T {
      try {
        return JSON.parse(input) as T;
      } catch (err) {
        const message = err instanceof Error ? err.message : String(err);
        throw new Error(`JSON parse failed: ${message}`, { cause: err });
      }
    }

    function safeParse<T>(input: string): T | null {
      try {
        return JSON.parse(input) as T;
      } catch {
        return null;
      }
    }

    try {
      const obj = parseJson<{ name: string }>('{"name":"Alice"}');
      console.log("Parsed:", obj.name);
      parseJson<{ x: number }>("invalid");
    } catch (err) {
      if (err instanceof Error) {
        console.error("Caught:", err.message);
        if (err.cause) console.error("Cause:", err.cause);
      }
    }

    const bad = safeParse<{ id: number }>("not json");
    console.log("Safe result:", bad);
    ```

=== "The Explanation"

    - **`err instanceof Error`** — Narrow `unknown` to access `.message` and `.cause`.
    - **`{ cause: err }`** — Error chaining: the original error is stored for debugging.
    - **`catch` without binding** — Use `catch { return null; }` when you don't need the error.
    - **`safeParse`** — Returns `T | null` instead of throwing; callers handle failures explicitly.

=== "The Terminal Output"

    ```bash
    Parsed: Alice
    Caught: JSON parse failed: Unexpected token 'i', "invalid" is not valid JSON
    Cause: SyntaxError: Unexpected token...
    Safe result: null
    ```

---

## Custom Error Classes

### Concept (The "What")

Custom errors extend `Error` and add domain-specific properties. Use a discriminated property (e.g. `code`) to distinguish error types. Ensure `Object.setPrototypeOf(this, CustomError.prototype)` so `instanceof` works correctly.

### Context (The "Why")

Generic `Error` objects don't convey domain meaning. A `ValidationError` with `field` and `value` is more actionable than a plain string. Custom errors enable `catch (e) { if (e instanceof ValidationError) { ... } }` and exhaustiveness checking.

=== "The Code"

    ```typescript
    // error-custom.ts
    class ValidationError extends Error {
      readonly code = "VALIDATION_ERROR" as const;
      constructor(
        message: string,
        public readonly field: string,
        public readonly value: unknown
      ) {
        super(message);
        this.name = "ValidationError";
        Object.setPrototypeOf(this, ValidationError.prototype);
      }
    }

    class NotFoundError extends Error {
      readonly code = "NOT_FOUND" as const;
      constructor(message: string, public readonly resource: string) {
        super(message);
        this.name = "NotFoundError";
        Object.setPrototypeOf(this, NotFoundError.prototype);
      }
    }

    function validateUser(id: string): { id: string; name: string } {
      if (!id || id.length < 3) {
        throw new ValidationError("ID too short", "id", id);
      }
      return { id, name: "User" };
    }

    function findUser(id: string): { id: string; name: string } {
      if (id !== "1") throw new NotFoundError("User not found", "user");
      return { id, name: "Alice" };
    }

    try {
      findUser("99");
    } catch (err) {
      if (err instanceof ValidationError) {
        console.log("Validation:", err.field, err.value);
      } else if (err instanceof NotFoundError) {
        console.log("Not found:", err.resource);
      } else {
        throw err;
      }
    }
    ```

=== "The Explanation"

    - **`Object.setPrototypeOf`** — Required when extending built-ins in ES5-style; ensures `instanceof` works.
    - **`readonly code`** — Discriminant for type narrowing. `as const` preserves literal type.
    - **`public readonly field`** — Parameter property; shorthand for `this.field = field`.
    - **`throw err`** — Rethrow unknown errors; don't swallow them.

=== "The Terminal Output"

    ```bash
    Not found: user
    ```

---

## Result Types

### Concept (The "What")

A **Result type** (or Either) represents success or failure explicitly. Instead of throwing, functions return `{ ok: true; value: T }` or `{ ok: false; error: E }`. Callers handle both cases; no `try/catch` needed.

### Context (The "Why")

Exceptions bypass control flow and can be hard to trace. Result types make failures part of the return type. TypeScript's exhaustiveness checking ensures you handle both branches. Common in functional style and API design.

=== "The Code"

    ```typescript
    // error-result.ts
    type Result<T, E = Error> =
      | { ok: true; value: T }
      | { ok: false; error: E };

    function divide(a: number, b: number): Result<number, string> {
      if (b === 0) return { ok: false, error: "Division by zero" };
      return { ok: true, value: a / b };
    }

    function parseId(input: string): Result<number, string> {
      const n = parseInt(input, 10);
      if (Number.isNaN(n)) return { ok: false, error: "Invalid number" };
      return { ok: true, value: n };
    }

    function compute(input: string): Result<number, string> {
      const idResult = parseId(input);
      if (!idResult.ok) return idResult;
      const divResult = divide(idResult.value, 2);
      if (!divResult.ok) return divResult;
      return { ok: true, value: divResult.value };
    }

    const r1 = compute("10");
    const r2 = compute("abc");
    const r3 = compute("0");

    console.log(r1.ok ? r1.value : r1.error);
    console.log(r2.ok ? r2.value : r2.error);
    console.log(r3.ok ? r3.value : r3.error);
    ```

=== "The Explanation"

    - **Discriminated union** — `ok` is the discriminant. TypeScript narrows on `if (!r.ok)`.
    - **Early return** — Propagate errors with `return idResult`; no need to unwrap.
    - **`Result<T, E>`** — Generic over success and error types. Default `E = Error`.
    - **Exhaustiveness** — `r.ok ? r.value : r.error` handles both branches; type-safe.

=== "The Terminal Output"

    ```bash
    5
    Invalid number
    Division by zero
    ```

---

## Error Boundaries

### Concept (The "What")

An **error boundary** is a boundary that catches errors and prevents them from propagating. In async code, wrap risky operations in a function that returns a Result or catches and logs. In UI frameworks (e.g. React), error boundaries catch render errors and show fallback UI.

### Context (The "Why")

A single unhandled rejection can crash an entire process. Error boundaries isolate failures: one failed request doesn't kill the server; one broken component doesn't blank the page. You centralize logging and recovery.

=== "The Code"

    ```typescript
    // error-boundaries.ts
    async function withBoundary<T>(
      fn: () => Promise<T>,
      onError: (err: unknown) => void = console.error
    ): Promise<T | null> {
      try {
        return await fn();
      } catch (err) {
        onError(err);
        return null;
      }
    }

    async function fetchUser(id: number): Promise<{ id: number; name: string }> {
      if (id < 0) throw new Error("Invalid ID");
      return { id, name: `User ${id}` };
    }

    async function main(): Promise<void> {
      const results = await Promise.allSettled([
        withBoundary(() => fetchUser(1)),
        withBoundary(() => fetchUser(-1)),
        withBoundary(() => fetchUser(2)),
      ]);

      for (const r of results) {
        if (r.status === "fulfilled" && r.value !== null) {
          console.log("User:", r.value.name);
        }
      }
    }
    main();
    ```

=== "The Explanation"

    - **`withBoundary`** — Wraps async work; catches errors and returns `null` instead of throwing.
    - **`onError`** — Optional callback for logging or metrics. Default: `console.error`.
    - **`Promise.allSettled`** — Each task runs independently; one failure doesn't affect others.
    - **`r.value !== null`** — Filter out failed fetches (where `withBoundary` returned `null`).

=== "The Terminal Output"

    ```bash
    User: User 1
    User: User 2
    # (Invalid ID error logged to stderr)
    ```

---

## Summary

| Pattern | Use Case |
|---------|----------|
| try/catch | Catch thrown errors; narrow with `instanceof` |
| Custom Error | Domain-specific errors with extra properties |
| Result type | Explicit success/failure; no exceptions |
| Error boundary | Isolate failures in async or UI |

!!! note "Error Cause"
    Use `new Error(message, { cause: err })` to chain errors. The `cause` property is available in modern runtimes for debugging.

!!! abstract "Result vs Exceptions"
    Use Result types when you expect failures (validation, parsing). Use exceptions for rare, unexpected failures (out of memory, programmer errors).
