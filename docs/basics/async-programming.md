# Async Programming

Asynchronous programming in TypeScript lets you perform non-blocking operations—fetching data, reading files, waiting for timers—without freezing your application. Promises and `async/await` are the foundation; Promise combinators orchestrate multiple async operations efficiently.

## Overview

JavaScript is single-threaded. When you call a slow operation (a network request, file I/O), the event loop keeps running other code. Promises represent a value that will be available later. `async/await` makes async code look synchronous while preserving non-blocking behavior. TypeScript tracks Promise types so you get full type safety.

## What You Will Learn

- **Promises** — Creating, chaining, and typing Promises
- **async/await** — Syntactic sugar for Promise-based code
- **Error handling** — try/catch, `.catch()`, and propagating errors
- **Promise combinators** — `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`

## Prerequisites

You should understand JavaScript functions, callbacks, and basic control flow. Familiarity with the event loop is helpful but not required.

!!! abstract "Single-Threaded Async"
    JavaScript runs on a single thread. Async operations (network, timers, file I/O) do not block—the event loop schedules callbacks when they complete. Promises and `async/await` let you express this flow without nested callbacks.

---

## Promises: The Foundation

### Concept (The "What")

A **Promise** is an object representing the eventual completion or failure of an asynchronous operation. It has three states: *pending*, *fulfilled*, or *rejected*. Once settled, it cannot change. You consume a Promise with `.then()`, `.catch()`, or `await`.

### Context (The "Why")

Before Promises, callbacks led to "callback hell"—nested, hard-to-read code. Promises provide a chainable API and a single place to handle errors. TypeScript infers `Promise<T>` from async functions and enforces that you handle the resolved type correctly.

!!! note "Promise States"
    A Promise is either *pending*, *fulfilled* (with a value), or *rejected* (with a reason). Once settled, it never changes. Always attach `.catch()` or use `try/catch` with `await` to handle rejections.

=== "The Code"

    ```typescript
    // async-promises.ts
    function fetchUser(id: number): Promise<{ id: number; name: string }> {
      return new Promise((resolve, reject) => {
        setTimeout(() => {
          if (id > 0) resolve({ id, name: `User ${id}` });
          else reject(new Error("Invalid user ID"));
        }, 100);
      });
    }

    fetchUser(1)
      .then((user) => console.log("User:", user.name))
      .catch((err) => console.error("Error:", err.message));

    const delay = (ms: number): Promise<void> =>
      new Promise((resolve) => setTimeout(resolve, ms));

    async function run(): Promise<void> {
      await delay(200);
      const user = await fetchUser(2);
      console.log("Async user:", user.name);
    }
    run();
    ```

=== "The Explanation"

    - **`Promise<{ id: number; name: string }>`** — The generic type is the resolved value.
    - **`resolve` / `reject`** — Call `resolve(value)` to fulfill, `reject(error)` to reject.
    - **`await fetchUser(2)`** — Pauses until the Promise settles; result is typed.

=== "The Terminal Output"

    ```bash
    User: User 1
    Async user: User 2
    ```

---

## async/await

### Concept (The "What")

**async/await** is syntactic sugar over Promises. An `async` function always returns a Promise. Inside it, `await` pauses execution until the Promise settles, then resumes with the resolved value.

### Context (The "Why")

Chained `.then()` calls can become hard to follow. `async/await` lets you write sequential logic with `try/catch` for errors.

!!! note "Sequential vs Parallel"
    Inside `async` functions, `await` runs one after another. For independent operations, use `Promise.all([...])` to run them in parallel and await the combined result.

=== "The Code"

    ```typescript
    // async-await.ts
    interface Product { id: number; name: string; price: number; }

    async function fetchProduct(id: number): Promise<Product> {
      await new Promise((r) => setTimeout(r, 50));
      return { id, name: `Product ${id}`, price: 9.99 * id } satisfies Product;
    }

    async function fetchCartTotal(productIds: number[]): Promise<number> {
      let total = 0;
      for (const id of productIds) {
        const product = await fetchProduct(id);
        total += product.price;
      }
      return total;
    }

    (async () => {
      const total = await fetchCartTotal([1, 2, 3]);
      console.log("Cart total:", total.toFixed(2));
    })();
    ```

=== "The Explanation"

    - **`async function fetchProduct`** — Returns `Promise<Product>`.
    - **`for...of` with await** — Sequential awaits. For parallel, use `Promise.all`.
    - **Return type inference** — TypeScript infers `Promise<number>` from `return total`.

=== "The Terminal Output"

    ```bash
    Cart total: 59.94
    ```

---

## Error Handling

### Concept (The "What")

Rejected Promises must be handled. Use `try/catch` with `await`, or `.catch()` on the Promise chain. `finally` runs regardless of success or failure.

### Context (The "Why")

Network failures and invalid input produce rejections. With `async/await`, `try/catch` works naturally. In strict mode, caught errors are typed as `unknown`—narrow before use.

!!! danger "Unhandled Rejections"
    An unhandled Promise rejection can crash Node.js or leave the app in an undefined state. Always attach `.catch()` to Promises you don't `await`, or use `try/catch` around `await`. Consider `process.on("unhandledRejection", ...)` for global logging in production.

=== "The Code"

    ```typescript
    // async-error-handling.ts
    async function fetchWithRetry<T>(fn: () => Promise<T>, retries = 3): Promise<T> {
      try {
        return await fn();
      } catch (err) {
        if (retries <= 0) throw err;
        await new Promise((r) => setTimeout(r, 100));
        return fetchWithRetry(fn, retries - 1);
      }
    }

    async function riskyFetch(): Promise<string> {
      if (Math.random() > 0.5) throw new Error("Network error");
      return "data";
    }

    (async () => {
      try {
        const data = await fetchWithRetry(riskyFetch);
        console.log("Success:", data);
      } catch (err) {
        console.error("Failed:", err instanceof Error ? err.message : err);
      } finally {
        console.log("Done.");
      }
    })();
    ```

=== "The Explanation"

    - **`try/catch` with await** — Rejections jump to `catch`.
    - **`err instanceof Error`** — Narrow `unknown` before accessing `.message`.
    - **`finally`** — Runs whether try succeeds or throws.

=== "The Terminal Output"

    ```bash
    Success: data
    Done.
    # Or: Failed: Network error / Done.
    ```

---

## Promise Combinators

### Concept (The "What")

| Combinator | Behavior | Use Case |
|------------|----------|----------|
| `Promise.all` | Resolves when all succeed; rejects on first failure | Parallel fetches |
| `Promise.allSettled` | Waits for all; returns status per Promise | Collect all outcomes |
| `Promise.race` | Resolves/rejects with first to settle | Timeouts |
| `Promise.any` | Resolves with first success; rejects if all fail | Fallback sources |

!!! ts57 "Promise Combinators and Type Inference"
    TypeScript 5.7+ infers tuple types from `Promise.all` precisely. `await Promise.all([p1, p2])` yields `[T1, T2]` when `p1: Promise<T1>` and `p2: Promise<T2>`. Use const type parameters when you need literal preservation in combinator results.

=== "The Code"

    ```typescript
    // async-combinators.ts
    const delay = (ms: number, v?: string) =>
      new Promise<string>((r) => setTimeout(() => r(v ?? "ok"), ms));

    (async () => {
      const [a, b] = await Promise.all([delay(50, "A"), delay(30, "B")]);
      console.log("all:", a, b);

      const settled = await Promise.allSettled([
        delay(20, "ok"),
        Promise.reject(new Error("fail")),
      ]);
      settled.forEach((r) =>
        console.log(r.status === "fulfilled" ? r.value : r.reason?.message)
      );

      const winner = await Promise.race([delay(100, "slow"), delay(20, "fast")]);
      console.log("race:", winner);

      const first = await Promise.any([delay(80, "first"), delay(30, "second")]);
      console.log("any:", first);
    })();
    ```

=== "The Explanation"

    - **`Promise.all`** — Returns `[string, string]`. Rejects if any rejects.
    - **`Promise.allSettled`** — Never rejects; each result has `status` and `value` or `reason`.
    - **`Promise.race`** — First to settle wins.
    - **`Promise.any`** — First success wins; rejects with `AggregateError` if all fail.

=== "The Terminal Output"

    ```bash
    all: A B
    ok
    fail
    race: fast
    any: second
    ```

---

## Summary

| Feature | Syntax | Use Case |
|---------|--------|----------|
| Promise | `new Promise((resolve, reject) => ...)` | Wrap callbacks |
| async/await | `async () => { const x = await p; }` | Sequential async |
| try/catch | `try { await p } catch (e) { }` | Error handling |
| Promise.all | `await Promise.all([p1, p2])` | Parallel, all succeed |
| Promise.allSettled | `await Promise.allSettled([p1, p2])` | Parallel, all outcomes |
| Promise.race | `await Promise.race([p1, timeout])` | Timeouts |
| Promise.any | `await Promise.any([p1, p2])` | First success |
