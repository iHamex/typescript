# Objects & Interfaces

Objects are the primary way to structure data in TypeScript. This chapter covers object types, interfaces, type aliases, and index signatures—the foundations for modeling domains like user profiles, product catalogs, and API payloads.

## Overview

In JavaScript, objects are flexible bags of properties. TypeScript adds structure: you declare which properties exist, their types, and whether they're required or optional. **Interfaces** and **type aliases** are two ways to define object shapes. Both support inheritance, optional properties, and index signatures for dynamic keys.

## What You Will Learn

- Object type syntax and property modifiers
- Interfaces vs type aliases
- Extending and intersecting types
- Index signatures for dynamic keys
- Readonly and optional properties

## Prerequisites

You should understand [Basic Types](basic-types.md) and [Functions](functions.md). Knowledge of JavaScript objects (properties, destructuring) is assumed.

---

## Object Types

**Concept**: An object type describes the shape of an object: its property names and their types. You can define it inline or via an interface/type alias.

**Context**: A user profile has `id`, `name`, and `email`. An API response might add `createdAt`. Typing these shapes prevents typos and wrong types.

=== "The Code"

    ```typescript
    // objects-types.ts

    // Inline object type
    const user: { id: number; name: string; email: string } = {
      id: 1,
      name: "Alice",
      email: "alice@example.com",
    };

    // Optional property
    type Product = {
      id: number;
      name: string;
      price: number;
      description?: string;  // optional
    };

    // Readonly properties
    type Config = {
      readonly apiUrl: string;
      readonly timeout: number;
    };

    const product: Product = {
      id: 1,
      name: "Widget",
      price: 9.99,
      // description omitted
    };

    const config: Config = { apiUrl: "https://api.example.com", timeout: 5000 };
    // config.apiUrl = "x";  // Error: Cannot assign to 'apiUrl' (readonly)

    console.log(user.name, product.name);
    ```

=== "The Explanation"

    - **Inline type**: `{ id: number; name: string }` defines shape directly. Use for one-off objects.
    - **`description?: string`**: Optional property. May be `undefined`. Caller can omit it.
    - **`readonly`**: Property cannot be reassigned after creation. Useful for config objects.
    - **`type Product`**: Type alias gives a name to the shape. Reuse across the codebase.

=== "The Terminal Output"

    ```
    Alice Widget
    ```

---

## Interfaces

**Concept**: An interface declares an object shape. It can be extended by other interfaces and implemented by classes. Interfaces are "open": you can declare the same interface multiple times and TypeScript merges them.

**Context**: A `User` interface might be extended to `AdminUser` with extra permissions. Multiple modules can add properties to a shared interface via declaration merging.

=== "The Code"

    ```typescript
    // objects-interfaces.ts

    interface User {
      id: number;
      name: string;
      email: string;
    }

    // Extending an interface
    interface AdminUser extends User {
      role: "admin";
      permissions: string[];
    }

    // Optional and readonly in interfaces
    interface ApiResponse<T> {
      data: T;
      status: number;
      message?: string;
      readonly requestId: string;
    }

    const admin: AdminUser = {
      id: 1,
      name: "Alice",
      email: "alice@example.com",
      role: "admin",
      permissions: ["read", "write", "delete"],
    };

    const response: ApiResponse<User> = {
      data: admin,
      status: 200,
      requestId: "req-123",
    };

    console.log(admin.permissions, response.requestId);
    ```

=== "The Explanation"

    - **`interface User`**: Declares a contract. Objects must have `id`, `name`, `email`.
    - **`extends User`**: `AdminUser` inherits all `User` properties and adds `role` and `permissions`.
    - **`ApiResponse<T>`**: Generic interface. `data` is typed as `T`.
    - **`readonly requestId`**: Set once, never changed. Good for request tracing.

=== "The Terminal Output"

    ```
    [ 'read', 'write', 'delete' ] req-123
    ```

---

## Type Aliases

**Concept**: Type aliases assign a name to any type—object, union, intersection, or primitive. They are not "open" like interfaces; each alias is a single definition.

**Context**: Unions like `Success | Error` or intersections like `User & Timestamped` are natural with type aliases. Object shapes can use either `interface` or `type`.

=== "The Code"

    ```typescript
    // objects-type-aliases.ts

    // Object type alias
    type Point = {
      x: number;
      y: number;
    };

    // Union type
    type Result<T> = { success: true; data: T } | { success: false; error: string };

    // Intersection type
    type Timestamped = { createdAt: Date; updatedAt: Date };
    type UserWithTimestamps = User & Timestamped;

    interface User {
      id: number;
      name: string;
    }

    function handleResult<T>(result: Result<T>): T | null {
      if (result.success) return result.data;
      console.error(result.error);
      return null;
    }

    const ok: Result<number> = { success: true, data: 42 };
    const err: Result<number> = { success: false, error: "Not found" };
    console.log(handleResult(ok), handleResult(err));
    ```

=== "The Explanation"

    - **`type Point`**: Alias for an object type. Equivalent to an interface for simple objects.
    - **`Result<T>`**: Discriminated union. Use `result.success` to narrow: `true` → `data`, `false` → `error`.
    - **`User & Timestamped`**: Intersection. Result has all properties from both. Use for composition.
    - **Interfaces vs types**: Use `interface` for object shapes you might extend. Use `type` for unions, intersections, and complex types.

=== "The Terminal Output"

    ```
    42 null
    ```

---

## Index Signatures

**Concept**: An index signature allows an object to have additional properties beyond those explicitly declared. You specify the type of keys and values.

**Context**: A cache might store `string → any` mappings. A record of environment variables might be `string → string`. Index signatures model these dynamic structures.

=== "The Code"

    ```typescript
    // objects-index-signatures.ts

    // Index signature: string keys, number values
    type Scores = {
      [key: string]: number;
    };

    // Mixing known and index signature
    type ProductCatalog = {
      totalCount: number;
      [productId: string]: number | string;  // values can be count or name
    };

    // Record utility type (built-in)
    type EnvVars = Record<string, string>;

    const scores: Scores = {
      alice: 95,
      bob: 87,
      charlie: 92,
    };

    const catalog: ProductCatalog = {
      totalCount: 3,
      "p1": 10,
      "p2": 5,
      "p3": "Special Item",
    };

    const env: EnvVars = { NODE_ENV: "development", PORT: "3000" };

    console.log(scores["alice"], catalog.totalCount, env.NODE_ENV);
    ```

=== "The Explanation"

    - **`[key: string]: number`**: Any string key maps to a number. Enables `scores["alice"]`, `scores["newKey"]`.
    - **Known + index**: `totalCount` is explicit; other keys use the index. Index value type must include known property types (`number | string`).
    - **`Record<string, string>`**: Built-in type equivalent to `{ [key: string]: string }`. Use for dictionaries.
    - **Key types**: Index keys can be `string` or `number` (numbers are converted to strings).

=== "The Terminal Output"

    ```
    95 3 development
    ```

---

## Interfaces vs Type Aliases

| Feature | Interface | Type Alias |
|---------|-----------|------------|
| Object shapes | ✅ | ✅ |
| Extends | `extends` | `&` (intersection) |
| Unions | ❌ | ✅ |
| Declaration merging | ✅ (open) | ❌ |
| Primitives, unions | ❌ | ✅ |

!!! note "When to Use Which"
    Prefer **interfaces** for object shapes that may be extended or implemented by classes. Prefer **type aliases** for unions, intersections, and mapped types.

!!! abstract "Declaration Merging"
    If you declare `interface Window { myProp: string }` in one file and again in another, TypeScript merges them. Useful for augmenting global types. Type aliases cannot be merged.

---

## Summary Table

| Concept | Syntax | Use Case |
|---------|--------|----------|
| Inline object | `{ a: number; b: string }` | One-off shapes |
| Optional | `prop?: T` | May be omitted |
| Readonly | `readonly prop: T` | Immutable after init |
| Interface | `interface X { ... }` | Extendable object contracts |
| Type alias | `type X = ...` | Unions, intersections, any type |
| Index signature | `[key: string]: T` | Dynamic keys |
| Record | `Record<K, V>` | Dictionary types |

---

## Next Steps

Learn how to implement these types with classes—inheritance, access modifiers, and abstract classes—in [Classes](classes.md).
