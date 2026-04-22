# Basic Types

TypeScript's type system starts with the building blocks: primitives, arrays, tuples, enums, and special types like `any`, `unknown`, `void`, and `never`. This chapter introduces each type with real-world examples you can run immediately.

## Overview

TypeScript adds **static typing** to JavaScript. Instead of discovering bugs at runtime when a string is passed where a number was expected, the compiler catches these errors before your code runs. Types act as documentation and contracts: they tell other developers (and your future self) exactly what shape of data a function expects or returns.

## What You Will Learn

- Primitive types: `string`, `number`, `boolean`, `bigint`, `symbol`
- Arrays and tuples for ordered collections
- Enums for named constants
- Special types: `any`, `unknown`, `void`, `never`
- When to use each type and common pitfalls

## Prerequisites

You should know basic JavaScript (variables, functions, objects). Familiarity with `npm` or `npx` is helpful for running examples. Install TypeScript 5.7+ with: `npm install -g typescript` or use `npx tsc` in a project.

---

## Primitives

**Concept**: Primitives are the simplest types. They represent single values: text, numbers, true/false, and unique identifiers.

**Context**: In plain JavaScript, you can assign any value to any variable. TypeScript constrains variables to their declared type, preventing accidental misuse (e.g., passing a user ID as a string when the API expects a number).

=== "The Code"

    ```typescript
    // basic-types-primitives.ts
    // Run with: npx ts-node basic-types-primitives.ts (or tsc + node)

    const userName: string = "Alice";
    const age: number = 30;
    const isActive: boolean = true;
    const bigId: bigint = 9007199254740993n;
    const uniqueKey: symbol = Symbol("userToken");

    function formatUserProfile(name: string, age: number, active: boolean): string {
      return `${name}, ${age} years old, ${active ? "active" : "inactive"}`;
    }

    console.log(formatUserProfile(userName, age, isActive));
    console.log("BigInt:", bigId.toString());
    console.log("Symbol:", uniqueKey.toString());
    ```

=== "The Explanation"

    - **`string`**: Text data. Use for names, IDs, messages.
    - **`number`**: Integers and floats. JavaScript has no separate `int` type.
    - **`boolean`**: `true` or `false`. Use for flags like `isActive`.
    - **`bigint`**: Arbitrary-precision integers. Append `n` to literals. Use when numbers exceed `Number.MAX_SAFE_INTEGER` (2^53 - 1).
    - **`symbol`**: Unique, immutable identifiers. Use for object keys or tokens that must never collide.

=== "The Terminal Output"

    ```
    Alice, 30 years old, active
    BigInt: 9007199254740993
    Symbol: Symbol(userToken)
    ```

---

## Arrays and Tuples

**Concept**: Arrays hold multiple values of the same type. Tuples hold a fixed number of values, each with its own type.

**Context**: A product catalog might store prices as `number[]`. A coordinate pair is better as `[number, number]`—a tuple—because order and length matter.

=== "The Code"

    ```typescript
    // basic-types-arrays-tuples.ts

    // Array of numbers (prices in a product catalog)
    const prices: number[] = [9.99, 19.99, 29.99];
    const names: Array<string> = ["Widget A", "Widget B", "Widget C"];

    // Tuple: [latitude, longitude]
    const coords: [number, number] = [40.7128, -74.006];
    // Tuple: [id, name, price]
    const product: [number, string, number] = [1, "Premium Widget", 49.99];

    function formatProduct([id, name, price]: [number, string, number]): string {
      return `#${id}: ${name} — $${price}`;
    }

    console.log(prices.map((p) => p.toFixed(2)));
    console.log(formatProduct(product));
    console.log(`Coordinates: ${coords[0]}, ${coords[1]}`);
    ```

=== "The Explanation"

    - **`number[]`** and **`Array<number>`**: Equivalent. Arrays can grow; all elements share the same type.
    - **`[number, number]`**: Tuple with exactly two numbers. Access by index: `coords[0]`, `coords[1]`.
    - **Destructuring in parameters**: `[id, name, price]` unpacks the tuple into named variables.
    - **Tuple order matters**: `[string, number]` is different from `[number, string]`.

=== "The Terminal Output"

    ```
    [ '9.99', '19.99', '29.99' ]
    #1: Premium Widget — $49.99
    Coordinates: 40.7128, -74.006
    ```

---

## Enums

**Concept**: Enums define a set of named constants. They make code more readable than magic strings or numbers.

**Context**: User roles (`"admin"`, `"user"`, `"guest"`) or order status (`"pending"`, `"shipped"`, `"delivered"`) are better expressed as enums than raw strings scattered across the codebase.

=== "The Code"

    ```typescript
    // basic-types-enums.ts

    // Numeric enum (default: 0, 1, 2, ...)
    enum OrderStatus {
      Pending,
      Shipped,
      Delivered,
    }

    // String enum (more readable in logs and APIs)
    enum UserRole {
      Admin = "ADMIN",
      User = "USER",
      Guest = "GUEST",
    }

    function canEditOrder(role: UserRole, status: OrderStatus): boolean {
      return role === UserRole.Admin || status === OrderStatus.Pending;
    }

    const role = UserRole.User;
    const status = OrderStatus.Shipped;
    console.log(canEditOrder(role, status)); // false
    console.log(UserRole.Admin); // "ADMIN"
    console.log(OrderStatus.Delivered); // 2
    ```

=== "The Explanation"

    - **Numeric enum**: Values auto-increment from 0. `OrderStatus.Shipped` is `1`.
    - **String enum**: Explicit values. Better for JSON, logs, and APIs—no magic numbers.
    - **Type safety**: `UserRole` and `OrderStatus` restrict variables to valid values only.
    - **Prefer string enums** for APIs; numeric enums for internal flags.

=== "The Terminal Output"

    ```
    false
    ADMIN
    2
    ```

---

## any, unknown, void, never

**Concept**: These special types handle edge cases: `any` opts out of checking, `unknown` is a safe alternative, `void` means "no return value," and `never` means "never returns."

**Context**: When integrating with untyped JavaScript libraries, `any` is tempting but dangerous. `unknown` forces you to narrow the type before use. `void` documents functions that perform side effects. `never` appears in exhaustive checks and functions that always throw.

=== "The Code"

    ```typescript
    // basic-types-special.ts

    // any: disables type checking (avoid when possible)
    function parseLegacyData(data: any): string {
      return String(data.value ?? "N/A");
    }

    // unknown: must narrow before use
    function safeParse(input: unknown): number {
      if (typeof input === "number") return input;
      if (typeof input === "string") return parseFloat(input);
      throw new Error("Expected number or string");
    }

    // void: function returns nothing
    function logMessage(msg: string): void {
      console.log(msg);
    }

    // never: function never returns (always throws or infinite loop)
    function throwError(message: string): never {
      throw new Error(message);
    }

    // never in exhaustive switch
    type Shape = { kind: "circle"; r: number } | { kind: "rect"; w: number; h: number };
    function area(s: Shape): number {
      switch (s.kind) {
        case "circle": return Math.PI * s.r ** 2;
        case "rect": return s.w * s.h;
        default: {
          const _exhaustive: never = s;
          return _exhaustive;
        }
      }
    }

    console.log(safeParse("42"));
    console.log(safeParse(100));
    logMessage("Done");
    console.log(area({ kind: "circle", r: 5 }));
    ```

=== "The Explanation"

    - **`any`**: Bypasses type checking. Use only when migrating from JS or for truly dynamic data.
    - **`unknown`**: Safe "top type." You must use `typeof`, `instanceof`, or type guards before using the value.
    - **`void`**: Return type of functions that don't return. `console.log` returns `void`.
    - **`never`**: For functions that never complete (throw, infinite loop) or in exhaustive checks. **`const _exhaustive: never = s`** ensures every `Shape` variant is handled; adding a new variant causes a compile error.

=== "The Terminal Output"

    ```
    42
    100
    Done
    78.53981633974483
    ```

---

## Summary Table

| Type | Use Case |
|------|----------|
| `string` | Text, IDs, messages |
| `number` | Integers, floats |
| `boolean` | Flags, conditions |
| `bigint` | Large integers beyond safe range |
| `symbol` | Unique keys, tokens |
| `T[]` / `Array<T>` | Homogeneous collections |
| `[A, B, C]` | Fixed-length, mixed types |
| `enum` | Named constants |
| `any` | Escape hatch (avoid) |
| `unknown` | Safe dynamic data |
| `void` | No return value |
| `never` | Never returns, exhaustive checks |

!!! note "Best Practice"
    Prefer `unknown` over `any` when you receive data from external sources. Always narrow `unknown` with type guards before use.

!!! danger "Avoid `any`"
    Using `any` disables type checking. Reserve it for legacy code or when no better option exists. Consider `unknown` and type guards instead.

---

## Next Steps

Learn how to type functions—parameters, return types, overloads, and generics—in [Functions](functions.md).
