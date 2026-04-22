# Type Inference

Type inference is TypeScript's ability to deduce types automatically from context. Understanding how inference works—including const assertions, the `satisfies` operator, and inference boundaries—helps you write less boilerplate while keeping full type safety.

## What You Will Learn

- **How inference works** — flow analysis, contextual typing, and inference directions
- **Const assertions** — preserving literal types with `as const`
- **The satisfies operator** — validating types without widening
- **Inference boundaries** — where inference stops and explicit types help

## Prerequisites

You should understand basic types, interfaces, and generics. Familiarity with literal types and union types helps.

---

## How Inference Works

### Concept (The "What")

**Type inference** is the process by which TypeScript determines types from values. Inference flows from initializers to variables, from arguments to parameters, from return expressions to function return types, and from context (e.g., callback parameters).

### Context (The "Why")

Explicitly annotating every variable is verbose and error-prone. Inference reduces noise and keeps types in sync with implementation. Knowing when TypeScript infers and when it does not prevents surprises.

=== "The Code"

    ```typescript
    // docs/advanced/examples/type-inference-basics.ts
    // Variable inference: from initializer
    const x = 42;           // x: number
    const s = 'hello';      // s: string
    const arr = [1, 2, 3];  // arr: number[]

    // Function return type inference
    function double(n: number) {
      return n * 2;  // return type inferred as number
    }

    // Parameter inference from usage (contextual typing)
    const nums = [1, 2, 3];
    nums.map((n) => n * 2);  // n inferred as number from nums

    // Callback parameter inference
    function run<T>(fn: (x: T) => void, value: T): void {
      fn(value);
    }
    run((x) => console.log(x.toFixed(2)), 42);  // x inferred as number

    // Inference from conditional
    function pick<T>(cond: boolean, a: T, b: T): T {
      return cond ? a : b;
    }
    const result = pick(true, 'a', 'b');  // result: string

    // Run
    console.log(x, s, double(10), result);
    ```

=== "The Explanation"

    - **`const x = 42`** — No annotation. TypeScript infers `number` from the literal. For `const`, the type is narrowed (e.g., `42` would infer literal `42` if not widened).
    - **`nums.map((n) => ...)`** — `n` is inferred from `nums`' element type. **Contextual typing** flows from the array to the callback.
    - **`run((x) => ..., 42)`** — `T` is inferred as `number` from the second argument. The callback's `x` then gets type `number` from `T`.
    - **`pick(true, 'a', 'b')`** — `T` is inferred as `string` from the common type of the two arguments.

    Run with: `npx tsx docs/advanced/examples/type-inference-basics.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/type-inference-basics.ts
    42 hello 20 a
    ```

---

## Const Assertions

### Concept (The "What")

A **const assertion** (`as const`) tells TypeScript to infer the narrowest possible type: literal types instead of widened primitives, readonly tuples instead of arrays, and readonly object properties.

### Context (The "Why")

Without `as const`, `['a', 'b']` is inferred as `string[]`, losing the tuple structure and literal types. Const assertions preserve exact shapes for discriminated unions, configuration objects, and immutable data.

=== "The Code"

    ```typescript
    // docs/advanced/examples/type-inference-const.ts
    // Without const: widened
    const arr1 = [1, 2, 3];       // number[]
    const obj1 = { a: 1, b: 2 };  // { a: number; b: number }

    // With as const: narrow
    const arr2 = [1, 2, 3] as const;       // readonly [1, 2, 3]
    const obj2 = { a: 1, b: 2 } as const;  // { readonly a: 1; readonly b: 2 }

    // Literal preservation
    const direction = 'north' as const;  // "north" not string
    type Direction = typeof direction;   // "north"

    // Tuple preservation
    const pair = ['key', 42] as const;   // readonly ["key", 42]
    type Key = (typeof pair)[0];          // "key"
    type Value = (typeof pair)[1];        // 42

    // Configuration objects
    const config = {
      theme: 'dark',
      port: 3000,
    } as const;

    function getConfig<K extends keyof typeof config>(key: K): (typeof config)[K] {
      return config[key];
    }
    const theme = getConfig('theme');  // "dark"
    const port = getConfig('port');   // 3000

    // Run
    console.log(arr2, obj2, direction, pair, theme, port);
    ```

=== "The Explanation"

    - **`as const`** — Applies to the entire expression. Arrays become readonly tuples; object properties become readonly literals.
    - **`typeof direction`** — Extracts the type. With `as const`, it is `"north"` (literal), not `string`.
    - **`(typeof pair)[0]`** — Tuple index access. `pair[0]` is `"key"`; `pair[1]` is `42`.
    - **`getConfig`** — Generic over keys. Return type is the value type at that key, preserving literals from `as const`.

    Run with: `npx tsx docs/advanced/examples/type-inference-const.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/type-inference-const.ts
    [ 1, 2, 3 ] { a: 1, b: 2 } north [ 'key', 42 ] dark 3000
    ```

---

## The satisfies Operator

### Concept (The "What")

The **`satisfies` operator** (TypeScript 4.9+) checks that a value conforms to a type without widening the inferred type. Unlike a type annotation, it preserves literal types and exact object shapes.

### Context (The "Why")

A type annotation like `const x: SomeType = value` widens the type to `SomeType`. If `SomeType` is a union or interface, you lose the specific literal or shape. `satisfies` validates while keeping the narrow type.

!!! ts57 "satisfies in TypeScript 4.9+"
    The `satisfies` operator was introduced in TypeScript 4.9 and is a cornerstone of TypeScript 5.7+ style. Use it for configuration objects and literal preservation.

=== "The Code"

    ```typescript
    // docs/advanced/examples/type-inference-satisfies.ts
    interface ColorMap {
      red: string;
      green: string;
      blue: string;
    }

    // With type annotation: widens to ColorMap
    const colors1: ColorMap = {
      red: '#ff0000',
      green: '#00ff00',
      blue: '#0000ff',
    };
    // colors1.red is string

    // With satisfies: validates but preserves literals
    const colors2 = {
      red: '#ff0000',
      green: '#00ff00',
      blue: '#0000ff',
    } satisfies ColorMap;
    // colors2.red is "#ff0000"

    // Catches typos
    // const bad = { red: '#f00', gren: '#0f0' } satisfies ColorMap;  // Error: gren

    // With union: preserves discriminant
    type Route =
      | { path: '/'; component: 'Home' }
      | { path: '/about'; component: 'About' }
      | { path: '/contact'; component: 'Contact' };

    const routes = [
      { path: '/', component: 'Home' },
      { path: '/about', component: 'About' },
      { path: '/contact', component: 'Contact' },
    ] satisfies Route[];

    // routes[0].path is "/" and routes[0].component is "Home"
    function getPath(route: Route): string {
      return route.path;
    }
    console.log(getPath(routes[0]), colors1.red, colors2.red);
    ```

=== "The Explanation"

    - **`satisfies ColorMap`** — Ensures the object has `red`, `green`, `blue` as strings. The inferred type keeps the literal values `"#ff0000"`, etc.
    - **`colors1.red`** — Type is `string` (widened). **`colors2.red`** — Type is `"#ff0000"` (preserved).
    - **`satisfies Route[]`** — Validates each element matches a `Route` variant. The array's element type is the union of the literal shapes, so `routes[0]` is `{ path: '/'; component: 'Home' }`.
    - **Typo detection** — `gren` instead of `green` causes a compile error because the object does not satisfy `ColorMap`.

    Run with: `npx tsx docs/advanced/examples/type-inference-satisfies.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/type-inference-satisfies.ts
    / #ff0000 #ff0000
    ```

---

## Inference Boundaries

### Concept (The "What")

**Inference boundaries** are points where TypeScript stops inferring or where inference fails. Empty arrays, untyped callbacks, and complex generic chains often need explicit type annotations to guide inference.

### Context (The "Why")

When inference produces `any[]` or `unknown`, or when overload resolution fails, adding strategic type annotations or type parameters resolves the issue. Knowing where to add them saves debugging time.

=== "The Code"

    ```typescript
    // docs/advanced/examples/type-inference-boundaries.ts
    // Empty array: inferred as any[] or never[] without annotation
    const empty1: number[] = [];
    const empty2 = [] as number[];

    // Callback without context
    function onEvent(cb: (e: Event) => void): void {
      cb({ type: 'click' } as Event);
    }
    // onEvent((e) => e.);  // e might be any without Event type

    // Explicit generic when inference is ambiguous
    function makePair<A, B>(a: A, b: B): [A, B] {
      return [a, b];
    }
    const p1 = makePair(1, 'a');                    // [number, string]
    const p2 = makePair<number, string>(1, 'a');    // Explicit

    // Inference from return type (reverse flow)
    function createUser(): { id: string; name: string } {
      return { id: '1', name: 'Alice' };
    }

    // Assertion when inference fails
    const json = JSON.parse('{"a":1}') as { a: number };

    // Run
    empty1.push(1);
    console.log(empty1, p1, createUser(), json);
    ```

=== "The Explanation"

    - **`const empty1: number[] = []`** — Annotation tells TypeScript the array holds numbers. Without it, `[]` infers as `never[]` (empty) or in some contexts `any[]`.
    - **`onEvent((e) => ...)`** — If the callback's parameter is untyped, `e` may be `any`. Passing a typed callback or annotating `e: Event` fixes it.
    - **`makePair<number, string>(1, 'a')`** — Explicit type parameters when inference would be ambiguous or when you want to override.
    - **`as { a: number }`** — `JSON.parse` returns `any`. Assertion provides a type when you know the shape.

    Run with: `npx tsx docs/advanced/examples/type-inference-boundaries.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/type-inference-boundaries.ts
    [ 1 ] [ 1, 'a' ] { id: '1', name: 'Alice' } { a: 1 }
    ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Inference flow | Variables from initializers; parameters from arguments; callbacks from context |
| Const assertions | `as const` preserves literals, readonly tuples, and exact object shapes |
| satisfies | Validates conformance without widening; preserves narrow types |
| Boundaries | Empty arrays, untyped callbacks, and JSON need explicit types |

Master inference to write concise, type-safe code. Use `as const` for literals and configs, `satisfies` when you need validation without widening, and explicit annotations at inference boundaries.
