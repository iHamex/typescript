# Working with JSON

JSON is the lingua franca of web APIs and configuration. TypeScript's type system does not validate JSON at runtime—`JSON.parse` returns `any`. This chapter covers type guards, validation, and Zod integration for type-safe JSON handling.

## Overview

`JSON.parse()` returns `any`, so you lose type safety. External data (API responses, config files) may not match your assumptions. Type guards and validation libraries ensure the shape at runtime before you use it. Zod provides a schema-first approach: define the shape once, get parsing and TypeScript types from it.

## What You Will Learn

- **JSON parsing** — `JSON.parse`, `JSON.stringify`, and their pitfalls
- **Type guards** — Runtime checks that narrow types
- **Validation** — Manual and library-based validation
- **Zod integration** — Schema definition, parsing, and inferred types

## Prerequisites

You should understand TypeScript interfaces, type predicates (`x is T`), and `unknown`. Familiarity with `JSON.parse` and `JSON.stringify` is assumed.

---

## JSON Parsing Basics

### Concept (The "What")

`JSON.parse(text)` parses a JSON string into a JavaScript value. It returns `any`—TypeScript does not know the shape. `JSON.stringify(value)` does the reverse. Both can throw: `parse` on invalid JSON, `stringify` on circular references or non-serializable values.

### Context (The "Why")

APIs return JSON strings; you parse them into objects. Without validation, malformed or unexpected data causes runtime errors. Always validate before trusting parsed data.

=== "The Code"

    ```typescript
    // json-parse-basics.ts
    interface User {
      id: number;
      name: string;
      email?: string;
    }

    function parseUser(input: string): User {
      const parsed = JSON.parse(input) as User;
      return parsed;
    }

    function safeParseUser(input: string): User | null {
      try {
        const parsed = JSON.parse(input);
        if (parsed && typeof parsed.id === "number" && typeof parsed.name === "string") {
          return parsed as User;
        }
        return null;
      } catch {
        return null;
      }
    }

    const valid = '{"id":1,"name":"Alice","email":"a@example.com"}';
    const invalid = '{"id":"not-an-umber","name":null}';

    console.log(parseUser(valid));
    console.log(safeParseUser(valid));
    console.log(safeParseUser(invalid));
    console.log(JSON.stringify(parseUser(valid)));
    ```

=== "The Explanation"

    - **`as User`** — Type assertion; no runtime check. Use only when you trust the source.
    - **`safeParseUser`** — Validates shape before returning. Returns `null` on invalid or malformed JSON.
    - **`typeof parsed.id === "number"`** — Basic runtime check. JSON numbers are numbers; JSON null is `null`.
    - **`JSON.stringify`** — Converts object to string. `undefined` and functions are omitted.

=== "The Terminal Output"

    ```bash
    { id: 1, name: 'Alice', email: 'a@example.com' }
    { id: 1, name: 'Alice', email: 'a@example.com' }
    null
    {"id":1,"name":"Alice","email":"a@example.com"}
    ```

---

## Type Guards for JSON

### Concept (The "What")

A **type guard** is a function that returns `value is Type`. It performs runtime checks and tells TypeScript to narrow the type when it returns `true`. Use for validating parsed JSON before use.

### Context (The "Why")

Manual validation with `typeof` and `in` is verbose. Type guards encapsulate the logic and reuse it. TypeScript narrows the type in the caller, so you get autocomplete and compile-time checks.

=== "The Code"

    ```typescript
    // json-type-guards.ts
    interface Product {
      id: string;
      name: string;
      price: number;
    }

    function isProduct(value: unknown): value is Product {
      return (
        typeof value === "object" &&
        value !== null &&
        "id" in value &&
        "name" in value &&
        "price" in value &&
        typeof (value as Record<string, unknown>).id === "string" &&
        typeof (value as Record<string, unknown>).name === "string" &&
        typeof (value as Record<string, unknown>).price === "number"
      );
    }

    function parseProduct(input: string): Product | null {
      try {
        const parsed: unknown = JSON.parse(input);
        return isProduct(parsed) ? parsed : null;
      } catch {
        return null;
      }
    }

    const json = '{"id":"p1","name":"Widget","price":19.99}';
    const product = parseProduct(json);
    if (product) {
      console.log(product.name, product.price.toFixed(2));
    }
    ```

=== "The Explanation"

    - **`value is Product`** — Type predicate. When `isProduct(x)` is true, TypeScript narrows `x` to `Product`.
    - **`typeof value === "object" && value !== null`** — JSON objects; `null` is also `typeof "object"`.
    - **`"id" in value`** — Property presence. Then narrow with `typeof` for each field.
    - **`(value as Record<string, unknown>)`** — Type assertion to access properties safely; the guard validates them.

=== "The Terminal Output"

    ```bash
    Widget 19.99
    ```

---

## Validation with Zod

### Concept (The "What")

**Zod** is a schema library. You define a schema (e.g. `z.object({ id: z.number(), name: z.string() })`), then parse input. Zod validates at runtime and infers the TypeScript type from the schema. Invalid input throws or returns a result with errors.

### Context (The "Why")

Manual type guards are repetitive and error-prone. Zod schemas are declarative and generate types automatically. You get validation, parsing, and type inference in one place. Common for API responses and config.

=== "The Code"

    ```typescript
    // json-zod.ts
    import { z } from "zod";

    const UserSchema = z.object({
      id: z.number(),
      name: z.string(),
      email: z.string().email().optional(),
    });

    type User = z.infer<typeof UserSchema>;

    function parseUserSafe(input: string): User | null {
      try {
        const parsed = JSON.parse(input);
        const result = UserSchema.safeParse(parsed);
        return result.success ? result.data : null;
      } catch {
        return null;
      }
    }

    function parseUserStrict(input: string): User {
      const parsed = JSON.parse(input);
      return UserSchema.parse(parsed);
    }

    const valid = '{"id":1,"name":"Alice","email":"a@example.com"}';
    const invalid = '{"id":"1","name":123}';

    console.log(parseUserSafe(valid));
    console.log(parseUserSafe(invalid));
    console.log(parseUserStrict(valid));
    ```

=== "The Explanation"

    - **`z.object({ ... })`** — Object schema. Each key has a type (e.g. `z.number()`, `z.string()`).
    - **`z.infer<typeof UserSchema>`** — TypeScript type inferred from the schema. No manual interface.
    - **`safeParse`** — Returns `{ success: true; data }` or `{ success: false; error }`. Does not throw.
    - **`parse`** — Throws `ZodError` on invalid input. Use when you want exceptions.

=== "The Terminal Output"

    ```bash
    { id: 1, name: 'Alice', email: 'a@example.com' }
    null
    { id: 1, name: 'Alice', email: 'a@example.com' }
    ```

---

## Zod: Advanced Patterns

### Concept (The "What")

Zod supports arrays, nested objects, unions, optional fields, and transforms. Use `.transform()` to coerce values (e.g. string to number). Use `.refine()` for custom validation.

### Context (The "Why")

APIs often return strings for numbers or dates. Transforms normalize data. Refinements enforce business rules (e.g. "price must be positive").

=== "The Code"

    ```typescript
    // json-zod-advanced.ts
    import { z } from "zod";

    const ProductSchema = z.object({
      id: z.string(),
      name: z.string().min(1),
      price: z.coerce.number().positive(),
      tags: z.array(z.string()).default([]),
    });

    const ApiResponseSchema = z.object({
      data: z.array(ProductSchema),
      total: z.number(),
    });

    type ApiResponse = z.infer<typeof ApiResponseSchema>;

    const raw = JSON.stringify({
      data: [
        { id: "p1", name: "Widget", price: "19.99", tags: ["sale"] },
        { id: "p2", name: "Gadget", price: 29.99 },
      ],
      total: 2,
    });

    const parsed = ApiResponseSchema.parse(JSON.parse(raw));
    console.log(parsed.data[0].price, typeof parsed.data[0].price);
    console.log(parsed.data[1].tags);
    ```

=== "The Explanation"

    - **`z.coerce.number()`** — Converts string `"19.99"` to number `19.99`.
    - **`z.string().min(1)`** — Non-empty string.
    - **`.default([])`** — If `tags` is missing, use `[]`.
    - **`z.array(ProductSchema)`** — Array of products; each element validated.

=== "The Terminal Output"

    ```bash
    19.99 number
    []
    ```

---

## Summary

| Approach | Use Case |
|----------|----------|
| `as T` | Trusted data; no validation |
| Type guards | Manual validation; reusable |
| Zod `safeParse` | Validation without throwing |
| Zod `parse` | Validation with exceptions |

!!! note "Install Zod"
    Run `npm install zod` to add Zod. It has no runtime dependencies.

!!! abstract "Schema as Source of Truth"
    Define the schema once; infer types with `z.infer`. Changes to the schema automatically update types.
