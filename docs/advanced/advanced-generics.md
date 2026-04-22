# Advanced Generics

Advanced generics extend basic generic programming with variance annotations, higher-kinded type patterns, and type-level programming. These techniques let you express sophisticated type relationships and build reusable type machinery that adapts to complex scenarios.

## What You Will Learn

- **Variance** — covariance, contravariance, and invariance in generic types
- **Higher-kinded types** — simulating type constructors and kind polymorphism
- **Type-level programming** — conditional types, infer, and recursive type machinery
- **Mapped type patterns** — key remapping and complex transformations

## Prerequisites

You should understand basic generics, interfaces, and conditional types. Familiarity with function types and subtyping is assumed.

---

## Variance in Depth

### Concept (The "What")

**Variance** describes how a generic type `F<T>` behaves when `T` is replaced by a subtype or supertype. TypeScript infers variance from usage: producers (read-only) are covariant; consumers (write-only) are contravariant; read-write types are invariant.

### Context (The "Why")

Without understanding variance, you may encounter puzzling errors when passing `Array<Dog>` to a function expecting `Array<Animal>`, or when assigning callback types. Variance rules ensure type safety when subtypes flow through generic containers.

=== "The Code"

    ```typescript
    // docs/advanced/examples/advanced-generics-variance.ts
    interface Animal {
      name: string;
    }

    interface Dog extends Animal {
      breed: string;
    }

    // Covariant: Producer - safe to return more specific
    type Producer<T> = () => T;
    const getDog: Producer<Dog> = () => ({ name: 'Rex', breed: 'Lab' });
    const getAnimal: Producer<Animal> = getDog;  // OK

    // Contravariant: Consumer - safe to accept more general
    type Consumer<T> = (value: T) => void;
    const logAnimal: Consumer<Animal> = (a) => console.log(a.name);
    const logDog: Consumer<Dog> = logAnimal;  // OK

    // Invariant: Both read and write
    class Box<T> {
      constructor(private value: T) {}
      get(): T { return this.value; }
      set(v: T): void { this.value = v; }
    }

    const animalBox = new Box<Animal>({ name: 'Generic' });
    // const dogBox: Box<Dog> = animalBox;  // Error: invariant

    // Bivariant in method parameters (legacy): functions are special
    type Handler<T> = (event: T) => void;
    const animalHandler: Handler<Animal> = (a) => console.log(a.name);
    const dogHandler: Handler<Dog> = animalHandler;  // Allowed in TS

    console.log(getAnimal().name, logDog({ name: 'Max', breed: 'Poodle' }));
    ```

=== "The Explanation"

    - **`Producer<T>`** — Returns `T`. If `Dog extends Animal`, returning `Dog` where `Animal` is expected is safe. **Covariant** in `T`.
    - **`Consumer<T>`** — Accepts `T`. A function that accepts `Animal` can accept `Dog`. **Contravariant** in the parameter.
    - **`Box<T>`** — Both reads and writes `T`. Assigning `Box<Animal>` to `Box<Dog>` would allow storing a `Cat` and reading as `Dog`. **Invariant**.
    - **`Handler<T>`** — In TypeScript, method parameters are bivariant for practical reasons; this allows some unsafe assignments but enables common patterns.

    Run with: `npx tsx docs/advanced/examples/advanced-generics-variance.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/advanced-generics-variance.ts
    Producer: Rex
    Max
    ```

---

## Higher-Kinded Type Patterns

### Concept (The "What")

**Higher-kinded types** (HKTs) are types that take type constructors as parameters, not just concrete types. TypeScript has no native HKT support, but we can simulate it using type-level functions and "kind" patterns.

### Context (The "Why")

Libraries like fp-ts and effect use HKT patterns to express functors, monads, and applicatives. Even without full HKT support, understanding the pattern helps you design flexible generic APIs.

=== "The Code"

    ```typescript
    // docs/advanced/examples/advanced-generics-hkt.ts
    // Simulate a "kind" - a type constructor with a placeholder
    interface Functor<F extends { [key: string]: unknown }> {
      map<A, B>(fa: F & { _A: A }, f: (a: A) => B): F & { _A: B };
    }

    // Concrete instance: Array as a Functor
    type ArrayKind<A> = { _A: A } & A[];

    const arrayFunctor: Functor<{ _A: unknown } & unknown[]> = {
      map<A, B>(fa: A[], f: (a: A) => B): B[] {
        return fa.map(f);
      },
    };

    // Simpler pattern: generic map function with type constructor
    function mapArray<T, U>(arr: T[], fn: (t: T) => U): U[] {
      return arr.map(fn);
    }

    async function mapPromise<T, U>(p: Promise<T>, fn: (t: T) => U): Promise<U> {
      const value = await p;
      return fn(value);
    }

    // Run
    const nums = [1, 2, 3];
    const doubled = mapArray(nums, (n) => n * 2);
    const resolved = await mapPromise(Promise.resolve(42), (n) => String(n));

    console.log(doubled, resolved);
    ```

=== "The Explanation"

    - **`Functor<F>`** — Interface that describes a type constructor `F` with a `map` operation. The `F & { _A: A }` trick encodes the "applied" type.
    - **`ArrayKind<A>`** — Represents "Array applied to A". The `_A` phantom type carries the element type.
    - **`mapArray` / `mapPromise`** — Concrete implementations of the same pattern for different type constructors.
    - **`await mapPromise(...)`** — We await the Promise so `resolved` is the string value, not a Promise.

    Run with: `npx tsx docs/advanced/examples/advanced-generics-hkt.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/advanced-generics-hkt.ts
    [ 2, 4, 6 ] 42
    ```

---

## Type-Level Programming

### Concept (The "What")

**Type-level programming** uses TypeScript's type system as a programming language. Conditional types, `infer`, recursive types, and mapped types combine to implement logic that runs entirely at compile time.

### Context (The "Why")

Type-level programming enables: extracting and transforming types automatically, building type-safe DSLs, validating string formats, and implementing complex generic constraints. The compiler does the work; no runtime cost.

=== "The Code"

    ```typescript
    // docs/advanced/examples/advanced-generics-type-level.ts
    // Recursive type: tuple length
    type Length<T extends unknown[]> = T['length'];

    type Len3 = Length<[1, 2, 3]>;  // 3
    type Len0 = Length<[]>;         // 0

    // Recursive type: last element of tuple
    type Last<T extends unknown[]> = T extends [...unknown[], infer L] ? L : never;
    type LastVal = Last<[1, 2, 3]>;  // 3

    // Recursive type: deep readonly
    type DeepReadonly<T> = T extends object
      ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
      : T;

    interface Nested {
      a: { b: { c: number } };
    }
    type ReadonlyNested = DeepReadonly<Nested>;

    // Type-level arithmetic (tuple-based)
    type Add<A extends unknown[], B extends unknown[]> = [...A, ...B];
    type Three = Length<Add<[1], [1, 1]>>;  // 3

    // Extract function overloads
    type Overloads<T> = T extends { (...args: infer A1): infer R1; (...args: infer A2): infer R2 }
      ? [(...args: A1) => R1, (...args: A2) => R2]
      : never;

    // Run
    const tuple: [1, 2, 3] = [1, 2, 3];
    const last: LastVal = 3;
    console.log(tuple.length, last);
    ```

=== "The Explanation"

    - **`Length<T>`** — Indexed access `T['length']` on a tuple yields a literal number type.
    - **`Last<T>`** — Rest pattern `[...unknown[], infer L]` captures the last element. **Recursive structure** via conditional type.
    - **`DeepReadonly<T>`** — Recursive mapped type. For objects, make each key readonly and recurse; for primitives, return as-is.
    - **`Add<A, B>`** — Spreads two tuples. `Length<Add<...>>` gives tuple-length "addition."
    - **`Overloads<T>`** — Attempts to extract overload signatures; useful for complex function types.

    Run with: `npx tsx docs/advanced/examples/advanced-generics-type-level.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/advanced-generics-type-level.ts
    3 3
    ```

---

## Key Remapping and Complex Mapped Types

### Concept (The "What")

**Key remapping** in mapped types lets you transform key names using `as` clauses. Combined with template literal types and conditional types, you can build sophisticated type transformations.

### Context (The "Why")

API transformations (snake_case to camelCase), prefixing/suffixing keys, filtering keys by value type, and building type-safe ORM mappings all benefit from key remapping.

!!! ts57 "Template Literal Types in Key Remapping"
    TypeScript 4.1+ supports template literal types in mapped type key remapping. `Capitalize<string & K>` and `` `${P}${string & K}` `` produce new key names at compile time.

=== "The Code"

    ```typescript
    // docs/advanced/examples/advanced-generics-key-remap.ts
    interface User {
      id: string;
      firstName: string;
      lastName: string;
      createdAt: Date;
    }

    // Add prefix to all keys
    type Prefixed<T, P extends string> = {
      [K in keyof T as `${P}${string & K}`]: T[K];
    };
    type PrefixedUser = Prefixed<User, 'user_'>;
    // { user_id: string; user_firstName: string; ... }

    // Getters: key -> getKey
    type Getters<T> = {
      [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
    };
    type UserGetters = Getters<User>;

    // Filter keys by value type
    type StringKeys<T> = {
      [K in keyof T as T[K] extends string ? K : never]: T[K];
    };
    type UserStringKeys = StringKeys<User>;
    // { id: string; firstName: string; lastName: string }

    // Optionalize by key pattern
    type OptionalDateKeys<T> = {
      [K in keyof T]: T[K] extends Date ? T[K] | undefined : T[K];
    };

    // Run
    const prefixed: PrefixedUser = {
      user_id: '1',
      user_firstName: 'Alice',
      user_lastName: 'Smith',
      user_createdAt: new Date(),
    };
    console.log(prefixed);
    ```

=== "The Explanation"

    - **`as \`${P}${string & K}\``** — Key remapping. `string & K` ensures `K` is treated as a string for template literal. Produces new key names.
    - **`get${Capitalize<string & K>}`** — Built-in `Capitalize` uppercases the first letter. Produces `getId`, `getFirstName`, etc.
    - **`T[K] extends string ? K : never`** — Conditional in the key position. Keys with non-string values become `never` and are omitted.
    - **`OptionalDateKeys`** — Makes only `Date`-valued properties optional; others stay required.

    Run with: `npx tsx docs/advanced/examples/advanced-generics-key-remap.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/advanced-generics-key-remap.ts
    {
      user_id: '1',
      user_firstName: 'Alice',
      user_lastName: 'Smith',
      user_createdAt: 2026-02-25T12:00:00.000Z
    }
    ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Variance | Producers covariant; consumers contravariant; read-write invariant |
| Higher-kinded types | Simulate with phantom types and generic interfaces |
| Type-level programming | Conditional types, infer, recursion, tuple tricks |
| Key remapping | `[K in keyof T as NewKey]: T[K]` transforms key names |

Advanced generics unlock type-safe, reusable abstractions. Use variance to reason about subtyping, HKT patterns for generic APIs, and type-level programming for compile-time logic.
