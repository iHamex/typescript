# Functions

Functions are the primary unit of reusable logic in TypeScript. This chapter covers function types, optional and rest parameters, overloads, and generics—the tools you need to write type-safe, flexible APIs.

## Overview

In TypeScript, functions are first-class: they can be assigned to variables, passed as arguments, and returned from other functions. The type system tracks parameter types and return types, catching mismatches at compile time. Well-typed functions make your code self-documenting and easier to refactor.

## What You Will Learn

- Function type syntax and inference
- Optional parameters and default values
- Rest parameters for variadic functions
- Function overloads for multiple signatures
- Generic functions for reusable, type-safe logic

## Prerequisites

You should understand [Basic Types](basic-types.md)—especially primitives, arrays, and the difference between `any` and `unknown`. Familiarity with JavaScript functions (arrow functions, `this`) is assumed.

---

## Function Types and Inference

**Concept**: Every function has a type: its parameter types and return type. TypeScript infers return types when you don't specify them, but explicit annotations improve clarity and catch errors.

**Context**: When building a user profile API, you want `getFullName(firstName, lastName)` to always return a `string`. Typing the function ensures callers get predictable results.

=== "The Code"

    ```typescript
    // functions-types.ts

    // Explicit parameter and return types
    function getFullName(firstName: string, lastName: string): string {
      return `${firstName} ${lastName}`;
    }

    // Arrow function with explicit types
    const formatPrice = (amount: number, currency: string): string => {
      return `${currency} ${amount.toFixed(2)}`;
    };

    // Function type as a variable
    type StringFormatter = (value: string) => string;
    const toUpperCase: StringFormatter = (value) => value.toUpperCase();

    // Callback with typed parameters
    function processItems(
      items: string[],
      transform: (item: string) => string
    ): string[] {
      return items.map(transform);
    }

    console.log(getFullName("Jane", "Doe"));
    console.log(formatPrice(19.99, "USD"));
    console.log(processItems(["a", "b", "c"], toUpperCase));
    ```

=== "The Explanation"

    - **Explicit return type**: `: string` documents and enforces the return value. Omit it to let TypeScript infer.
    - **`type StringFormatter`**: A function type alias. Use for callbacks and higher-order functions.
    - **`transform: (item: string) => string`**: Inline function type. The callback receives a string and returns a string.
    - **Inference**: `processItems` infers that `transform` must match `(item: string) => string`.

=== "The Terminal Output"

    ```
    Jane Doe
    USD 19.99
    [ 'A', 'B', 'C' ]
    ```

---

## Optional and Default Parameters

**Concept**: Parameters can be optional (caller may omit them) or have default values. Optional parameters use `?`; default parameters use `= value`.

**Context**: A search function might have optional filters: `searchProducts(query, limit?)`. A paginator might default to `pageSize = 10`.

=== "The Code"

    ```typescript
    // functions-optional-defaults.ts

    // Optional parameter (?)
    function searchProducts(query: string, limit?: number): string[] {
      const results = [`Result 1: ${query}`, `Result 2: ${query}`];
      return limit !== undefined ? results.slice(0, limit) : results;
    }

    // Default parameter
    function paginate(items: string[], pageSize: number = 10): string[][] {
      const pages: string[][] = [];
      for (let i = 0; i < items.length; i += pageSize) {
        pages.push(items.slice(i, i + pageSize));
      }
      return pages;
    }

    // Optional must come after required
    function createUser(name: string, email?: string, role: string = "user"): object {
      return { name, email: email ?? "noreply@example.com", role };
    }

    console.log(searchProducts("widget", 1));
    console.log(paginate(["a", "b", "c", "d", "e"], 2));
    console.log(createUser("Alice"));
    ```

=== "The Explanation"

    - **`limit?: number`**: Caller can omit `limit`; inside the function it may be `undefined`.
    - **`pageSize: number = 10`**: If omitted, `pageSize` is 10. Default parameters can follow required ones.
    - **Parameter order**: Required parameters first, then optional, then defaults. Mixing is allowed but keep required params first.
    - **`email ?? "noreply@example.com"`**: Nullish coalescing for default when `email` is `undefined` or `null`.

=== "The Terminal Output"

    ```
    [ 'Result 1: widget' ]
    [ [ 'a', 'b' ], [ 'c', 'd' ], [ 'e' ] ]
    { name: 'Alice', email: 'noreply@example.com', role: 'user' }
    ```

---

## Rest Parameters

**Concept**: Rest parameters collect the "rest" of the arguments into a single array. They enable variadic functions—functions that accept any number of arguments.

**Context**: A logger might accept multiple messages: `log("error", "msg1", "msg2")`. A sum function might take any number of numbers: `sum(1, 2, 3, 4)`.

=== "The Code"

    ```typescript
    // functions-rest.ts

    // Rest parameter: all remaining args as an array
    function sum(...numbers: number[]): number {
      return numbers.reduce((a, b) => a + b, 0);
    }

    // Rest with other parameters
    function log(level: string, ...messages: string[]): void {
      const prefix = `[${level}]`;
      console.log(prefix, ...messages);
    }

    // Typed rest for building objects
    function mergeObjects<T extends object>(...objects: T[]): T {
      return Object.assign({}, ...objects) as T;
    }

    console.log(sum(1, 2, 3, 4, 5));
    log("INFO", "User logged in", "Session started");
    console.log(mergeObjects({ a: 1 }, { b: 2 }));
    ```

=== "The Explanation"

    - **`...numbers: number[]`**: Collects all arguments into `numbers`. Must be the last parameter.
    - **`...messages: string[]`**: After `level`, all remaining args are strings in `messages`.
    - **`mergeObjects<T extends object>`**: Generic function; `T` is inferred from the spread objects. Ensures return type matches input shape.
    - **Rest params are always arrays**: Type them as `T[]` for the element type.

=== "The Terminal Output"

    ```
    15
    [INFO] User logged in Session started
    { a: 1, b: 2 }
    ```

---

## Function Overloads

**Concept**: Overloads let one function have multiple call signatures. TypeScript picks the correct signature based on the arguments. Implementation must handle all cases.

**Context**: An API might accept `getUser(id: number)` or `getUser(username: string)`. Overloads document both forms and ensure the return type matches.

=== "The Code"

    ```typescript
    // functions-overloads.ts

    type User = { id: number; name: string };

    const users: User[] = [
      { id: 1, name: "Alice" },
      { id: 2, name: "Bob" },
    ];

    // Overload signatures
    function getUser(id: number): User | undefined;
    function getUser(name: string): User | undefined;
    function getUser(idOrName: number | string): User | undefined {
      if (typeof idOrName === "number") {
        return users.find((u) => u.id === idOrName);
      }
      return users.find((u) => u.name === idOrName);
    }

    const byId = getUser(1);
    const byName = getUser("Bob");
    console.log(byId?.name, byName?.id);
    ```

=== "The Explanation"

    - **Overload signatures**: First two declarations are the "public" API. No implementation body.
    - **Implementation signature**: Third declaration has the body. Parameter type must be a superset of all overloads (`number | string`).
    - **Return type**: Each overload can specify its own return type. Implementation must satisfy all.
    - **Call-site inference**: `getUser(1)` and `getUser("Bob")` are correctly typed based on the argument.

=== "The Terminal Output"

    ```
    Alice 2
    ```

---

## Generic Functions

**Concept**: Generics parameterize types. A generic function works with any type while preserving type safety. The type parameter is inferred from usage or specified explicitly.

**Context**: A `first<T>(arr: T[])` function returns the first element. The return type is `T`, not `any`—so `first(strings)` returns `string`, and `first(numbers)` returns `number`.

=== "The Code"

    ```typescript
    // functions-generics.ts

    // Generic: T is inferred from the array
    function first<T>(arr: T[]): T | undefined {
      return arr[0];
    }

    // Generic with constraint
    function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
      return obj[key];
    }

    // Generic for API responses
    function wrapResponse<T>(data: T): { data: T; timestamp: number } {
      return { data, timestamp: Date.now() };
    }

    const user = { id: 1, name: "Alice", role: "admin" };
    console.log(first([1, 2, 3]));
    console.log(getProperty(user, "name"));
    console.log(wrapResponse({ id: 1, title: "Post" }));
    ```

=== "The Explanation"

    - **`first<T>`**: `T` is a type parameter. `first([1,2,3])` infers `T = number`, so return type is `number | undefined`.
    - **`K extends keyof T`**: `K` must be a key of `T`. Ensures `getProperty(user, "name")` returns `string`, and `getProperty(user, "invalid")` is a compile error.
    - **`T[K]`**: Indexed access type. The type of `obj[key]` when `key` is `K`.
    - **`wrapResponse<T>`**: Wraps any `T` in a response object. Type is preserved through the wrapper.

=== "The Terminal Output"

    ```
    1
    Alice
    { data: { id: 1, title: 'Post' }, timestamp: 1730000000000 }
    ```

---

## Summary Table

| Feature | Syntax | Use Case |
|---------|--------|----------|
| Function type | `(x: T) => R` | Callbacks, variables |
| Optional param | `x?: T` | Caller may omit |
| Default param | `x: T = v` | Fallback value |
| Rest param | `...xs: T[]` | Variadic functions |
| Overloads | Multiple signatures + 1 impl | Multiple call patterns |
| Generics | `<T>(x: T) => T` | Reusable, type-preserving logic |

!!! note "Overload Order"
    Put more specific overloads before more general ones. TypeScript matches from top to bottom.

!!! abstract "Generic Constraints"
    Use `extends` to constrain generics: `T extends object`, `K extends keyof T`. This narrows the type and enables safe property access.

---

## Next Steps

Learn how to model objects and data structures with [Objects & Interfaces](objects-interfaces.md).
