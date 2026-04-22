# Metaprogramming

Metaprogramming is code that manipulates or introspects other code at runtime. In JavaScript and TypeScript, this includes Proxies, the Reflect API, and runtime type manipulation. These tools enable dynamic behavior, validation, and framework-like features.

## What You Will Learn

- Proxies — intercepting property access and method calls
- Reflect API — mirror of Proxy traps; standardized operations
- Runtime type manipulation — validating and transforming at runtime
- Use cases — validation, logging, lazy loading, and ORMs

## Prerequisites

You should understand objects, property access, and functions. Familiarity with decorators helps.

---

## Proxies

### Concept (The "What")

A **Proxy** wraps an object and intercepts operations: property access, assignment, deletion, and more. You define **traps** (e.g., `get`, `set`, `has`) that run when those operations occur. The proxy forwards to the target or returns custom values.

### Context (The "Why")

Proxies enable validation, logging, lazy loading, and reactive systems. Frameworks use them for change detection (Vue 3) and ORM magic (MobX). You can make an object behave like it has properties it doesn't.

=== "The Code"

    ```typescript
    // docs/advanced/examples/metaprogramming-proxy.ts
    const target = { name: 'Alice', age: 30 };

    const proxy = new Proxy(target, {
      get(obj, prop: string) {
        console.log(`Getting ${prop}`);
        return obj[prop as keyof typeof obj];
      },
      set(obj, prop: string, value: unknown) {
        if (prop === 'age' && typeof value === 'number' && (value < 0 || value > 150)) {
          throw new Error('Invalid age');
        }
        (obj as Record<string, unknown>)[prop] = value;
        return true;
      },
    });

    console.log(proxy.name);
    proxy.age = 25;
    console.log(proxy.age);
    ```

=== "The Explanation"

    - **`new Proxy(target, handler)`** — Creates proxy. Operations on proxy go through handler.
    - **`get` trap** — Intercepts `proxy.x`. Return value for the property.
    - **`set` trap** — Intercepts `proxy.x = y`. Validate, then assign. Return `true` for success.
    - **`target`** — The underlying object. Proxies can forward to it or ignore it.

    Run with: `npx tsx docs/advanced/examples/metaprogramming-proxy.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/metaprogramming-proxy.ts
    Getting name
    Alice
    Getting age
    25
    ```

---

## Reflect API

### Concept (The "What")

**Reflect** provides static methods that mirror Proxy traps: `Reflect.get`, `Reflect.set`, `Reflect.has`, etc. They perform the default behavior for each operation. Use Reflect inside traps to forward operations correctly.

### Context (The "Why")

Calling `obj[prop]` or `prop in obj` inside a trap can bypass the proxy or cause recursion. Reflect performs the "default" operation and works correctly with proxies. It also provides a consistent API (e.g., `Reflect.set` returns boolean).

=== "The Code"

    ```typescript
    // docs/advanced/examples/metaprogramming-reflect.ts
    const target = { a: 1, b: 2 };

    const proxy = new Proxy(target, {
      get(obj, prop) {
        console.log('get', prop);
        return Reflect.get(obj, prop);
      },
      set(obj, prop, value) {
        console.log('set', prop, value);
        return Reflect.set(obj, prop, value);
      },
      has(obj, prop) {
        console.log('has', prop);
        return Reflect.has(obj, prop);
      },
    });

    proxy.a = 10;
    console.log(proxy.b);
    console.log('a' in proxy);
    ```

=== "The Explanation"

    - **`Reflect.get(obj, prop)`** — Same as `obj[prop]` but as a function. Works with proxies.
    - **`Reflect.set(obj, prop, value)`** — Same as `obj[prop] = value`. Returns boolean.
    - **`Reflect.has(obj, prop)`** — Same as `prop in obj`.
    - **Forwarding** — Use Reflect in traps to invoke default behavior without bypassing the proxy chain.

    Run with: `npx tsx docs/advanced/examples/metaprogramming-reflect.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/metaprogramming-reflect.ts
    set a 10
    get b
    2
    has a
    true
    ```

---

## Runtime Type Manipulation

### Concept (The "What")

**Runtime type manipulation** validates or transforms data based on type information. TypeScript types are erased at compile time, so you need runtime checks (e.g., `typeof`, `instanceof`, or libraries like Zod) to enforce types at runtime.

### Context (The "Why")

API responses, user input, and config files are untyped at runtime. Validation ensures data matches expected shapes. Proxies can enforce validation on property access.

!!! danger "Types are erased at runtime"
    TypeScript types exist only at compile time. At runtime, you must use predicates, Zod, io-ts, or similar to validate data.

=== "The Code"

    ```typescript
    // docs/advanced/examples/metaprogramming-runtime.ts
    function createValidatedObject<T extends object>(
      schema: Record<keyof T, (v: unknown) => boolean>,
      defaults: T
    ): T {
      const store = { ...defaults };

      return new Proxy(store, {
        set(obj, prop: string, value: unknown) {
          const validator = schema[prop as keyof T];
          if (validator && !validator(value)) {
            throw new Error(`Invalid value for ${prop}`);
          }
          (obj as Record<string, unknown>)[prop] = value;
          return true;
        },
      }) as T;
    }

    const config = createValidatedObject(
      {
        port: (v): v is number => typeof v === 'number' && v > 0,
        host: (v): v is string => typeof v === 'string',
      },
      { port: 3000, host: 'localhost' }
    );

    config.port = 8080;
    // config.port = -1;  // Throws
    console.log(config);
    ```

=== "The Explanation"

    - **`createValidatedObject`** — Takes a schema (validator per key) and defaults. Proxy validates on `set`.
    - **Schema** — Each key maps to a predicate. Return `true` if value is valid.
    - **Runtime only** — TypeScript cannot enforce this at compile time; validation is runtime.
    - **Zod, io-ts** — Libraries that provide schema-based validation with TypeScript inference.

    Run with: `npx tsx docs/advanced/examples/metaprogramming-runtime.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/metaprogramming-runtime.ts
    { port: 8080, host: 'localhost' }
    ```

---

## Use Cases

### Concept (The "What")

Proxies and Reflect enable: **lazy loading** (compute on first access), **logging** (trace all access), **immutability** (block `set`), and **default values** (return default when property is undefined).

=== "The Code"

    ```typescript
    // docs/advanced/examples/metaprogramming-usecases.ts
    function lazy<T>(factory: () => T): T {
      let value: T | undefined;
      return new Proxy({} as T, {
        get(_, prop) {
          if (!value) value = factory();
          return (value as Record<string, unknown>)[prop];
        },
      });
    }

    const heavy = lazy(() => {
      console.log('Computing...');
      return { data: [1, 2, 3] };
    });
    console.log(heavy.data);
    console.log(heavy.data);
    ```

=== "The Explanation"

    - **`lazy`** — Proxy defers `factory()` until first property access. Subsequent access uses cached value.
    - **`get` trap** — On first access, call `factory()`, cache, then return property. Later accesses use cache.
    - **Use cases** — Lazy init, logging, validation, reactive state, virtual properties.

    Run with: `npx tsx docs/advanced/examples/metaprogramming-usecases.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/metaprogramming-usecases.ts
    Computing...
    [ 1, 2, 3 ]
    [ 1, 2, 3 ]
    ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Proxy | Intercept get, set, has, etc. Use for validation, logging, lazy loading |
| Reflect | Mirror of Proxy traps; use to forward operations correctly |
| Runtime types | Validate with predicates or Zod; types are erased at compile time |
| Use cases | Lazy loading, validation, immutability, reactive systems |

Proxies and Reflect enable powerful metaprogramming. Use them for cross-cutting concerns. Prefer Reflect over direct property access in traps. Combine with runtime validation for type-safe dynamic behavior.
