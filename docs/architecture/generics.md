# Generics

Generics let you write reusable code that works with many types while preserving type safety. Instead of duplicating logic for `string`, `number`, or custom types, you parameterize your functions, classes, and types.

## What You Will Learn

- **Generic functions** — type parameters in functions
- **Generic classes** — type parameters in classes
- **Constraints** — limiting what types a generic can accept
- **Variance** — how generics behave with subtyping (in, out, invariant)
- **Utility types** — built-in generics like `Partial`, `Pick`, `Record`

## Prerequisites

You should understand TypeScript basics: interfaces, type aliases, and function signatures. Familiarity with JavaScript arrays and objects is assumed.

---

## Generic Functions

### Concept (The "What")

A **generic function** has one or more type parameters (e.g. `<T>`) that are inferred from usage or specified explicitly. The same function can operate on different types without losing type information.

### Context (The "Why")

Without generics, you either repeat code for each type or resort to `any`, which discards type safety. Generics give you a single implementation that stays type-safe across all supported types.

### The Code

```typescript
// generics-functions.ts
function identity<T>(value: T): T {
  return value;
}

function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

function pair<A, B>(a: A, b: B): [A, B] {
  return [a, b];
}

function map<T, U>(arr: T[], fn: (item: T) => U): U[] {
  return arr.map(fn);
}

// Run
const idNum = identity(42);
const idStr = identity('hello');
const firstItem = first([1, 2, 3]);
const p = pair('key', 100);
const doubled = map([1, 2, 3], (n) => n * 2);

console.log(idNum, idStr, firstItem, p, doubled);
```

### The Analysis

- **`identity<T>(value: T): T`** — `T` is inferred from the argument. `identity(42)` yields `T = number`; `identity('hello')` yields `T = string`.
- **`first<T>(arr: T[]): T | undefined`** — The return type matches the element type. `first([1,2,3])` returns `number | undefined`.
- **`pair<A, B>`** — Multiple type parameters. Each is inferred from its corresponding argument.
- **`map<T, U>`** — `T` from the array, `U` from the callback's return type. The output array is `U[]`.

---

## Generic Classes

### Concept (The "What")

A **generic class** has type parameters that apply to its properties and methods. Each instance can be created with a specific type, and that type flows through the class.

### Context (The "Why")

Data structures like stacks, queues, and repositories are naturally generic: they hold "some type" of item. Generic classes let you implement them once and reuse them with full type safety.

### The Code

```typescript
// generics-classes.ts
class Box<T> {
  constructor(private value: T) {}

  getValue(): T {
    return this.value;
  }

  setValue(value: T): void {
    this.value = value;
  }
}

class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  get size(): number {
    return this.items.length;
  }
}

// Run
const numberBox = new Box(42);
const stringBox = new Box('hello');

const stack = new Stack<number>();
stack.push(1);
stack.push(2);
const top = stack.pop();

console.log(numberBox.getValue(), stringBox.getValue(), top);
```

### The Analysis

- **`class Box<T>`** — `T` is the type of the stored value. It's used in the constructor, `getValue`, and `setValue`.
- **`private value: T`** — The property type is tied to the class's type parameter.
- **`new Box(42)`** — TypeScript infers `T = number`. No explicit type argument needed.
- **`new Stack<number>()`** — Explicit type argument. `push` and `pop` work with `number` only.

---

## Generic Constraints

### Concept (The "What")

**Constraints** restrict what types a generic parameter can accept. The syntax `T extends SomeType` means "T must be assignable to SomeType." You can then use properties or methods of `SomeType` on values of type `T`.

### Context (The "Why")

Sometimes you need to call a method or access a property that not all types have. Constraints let you express "T must have at least these members" so the compiler allows the operations.

### The Code

```typescript
// generics-constraints.ts
interface HasLength {
  length: number;
}

function logLength<T extends HasLength>(value: T): T {
  console.log(value.length);
  return value;
}

function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

interface User {
  id: string;
  name: string;
  email: string;
}

// Run
logLength('hello');
logLength([1, 2, 3]);
// logLength(42);  // Error: number doesn't have length

const user: User = { id: '1', name: 'Alice', email: 'a@b.com' };
const name = getProperty(user, 'name');
console.log(name);
```

### The Analysis

- **`T extends HasLength`** — `T` must have a `length` property. Both `string` and `array` satisfy this.
- **`logLength(42)`** — Would fail: `number` has no `length`.
- **`K extends keyof T`** — `K` must be a key of `T`. Ensures `obj[key]` is valid.
- **`T[K]`** — Indexed access type. The return type matches the property type.

---

## Variance

### Concept (The "What")

**Variance** describes how generic types behave with subtyping. A `Box<Animal>` can be used where `Box<Dog>` is expected only if `Box` is covariant in its type parameter. TypeScript uses structural typing and checks assignability at use sites.

### Context (The "Why")

Understanding variance prevents subtle bugs when passing generic containers to functions or storing them in variables. It explains why `Array<Dog>` is not assignable to `Array<Animal>` when used in certain ways.

### The Code

```typescript
// generics-variance.ts
interface Animal {
  name: string;
}

interface Dog extends Animal {
  breed: string;
}

// Covariance: Producer (read-only) - safe to return more specific
type Producer<T> = () => T;

const getDog: Producer<Dog> = () => ({ name: 'Rex', breed: 'Lab' });
const getAnimal: Producer<Animal> = getDog;  // OK: Dog extends Animal

// Contravariance: Consumer (write-only) - safe to accept more general
type Consumer<T> = (value: T) => void;

const logAnimal: Consumer<Animal> = (a) => console.log(a.name);
const logDog: Consumer<Dog> = logAnimal;  // OK: can pass Dog to Animal consumer

// Invariance: Both read and write - must match exactly
class Box<T> {
  constructor(private value: T) {}
  get(): T { return this.value; }
  set(v: T): void { this.value = v; }
}

const animalBox: Box<Animal> = new Box<Animal>({ name: 'Generic' });
// const dogBox: Box<Dog> = animalBox;  // Error: would allow set(cat)
```

### The Analysis

- **Producer** — Returns `T`. If `Dog extends Animal`, returning a `Dog` where `Animal` is expected is safe. Covariant.
- **Consumer** — Accepts `T`. A function that accepts `Animal` can accept `Dog`. Contravariant in the parameter.
- **Box** — Both reads and writes `T`. Assigning `Box<Animal>` to `Box<Dog>` would allow storing a `Cat` and reading it as `Dog`. Invariant.

---

## Built-in Utility Types

### Concept (The "What")

TypeScript provides **utility types** that are generic type transformations. They use conditional types, mapped types, and key manipulation to produce new types from existing ones.

### Context (The "Why")

Utility types eliminate boilerplate when making properties optional, picking a subset, omitting keys, or building records. They are the building blocks for many custom type utilities.

### The Code

```typescript
// generics-utility-types.ts
interface Product {
  id: string;
  name: string;
  price: number;
}

type PartialProduct = Partial<Product>;
type RequiredProduct = Required<PartialProduct>;
type NameAndPrice = Pick<Product, 'name' | 'price'>;
type ProductWithoutId = Omit<Product, 'id'>;
type ProductRecord = Record<'a' | 'b', Product>;

type NonNullableId = NonNullable<string | null | undefined>;
type ExtractStrings = Extract<string | number, string>;
type ExcludeNumbers = Exclude<string | number, number>;

// Run
const partial: PartialProduct = { name: 'Widget' };
const picked: NameAndPrice = { name: 'Gadget', price: 9.99 };
const record: ProductRecord = {
  a: { id: '1', name: 'A', price: 10 },
  b: { id: '2', name: 'B', price: 20 },
};

console.log(partial, picked, record);
```

### The Analysis

- **`Partial<T>`** — Makes all properties optional. Equivalent to `{ [K in keyof T]?: T[K] }`.
- **`Required<T>`** — Makes all properties required. Removes optionality.
- **`Pick<T, K>`** — Keeps only keys in `K`. `Pick<Product, 'name' | 'price'>` has `name` and `price`.
- **`Omit<T, K>`** — Removes keys in `K`. Opposite of Pick.
- **`Record<K, V>`** — Object type with keys `K` and values `V`.
- **`NonNullable<T>`** — Removes `null` and `undefined` from `T`.
- **`Extract<T, U>`** — Keeps only members of `T` assignable to `U`.
- **`Exclude<T, U>`** — Removes members of `T` assignable to `U`.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Generic functions | Type parameters inferred or specified; single implementation, many types |
| Generic classes | Type parameters on the class; each instance has a fixed type |
| Constraints | `T extends U` restricts `T` so you can use `U`'s members |
| Variance | Producers covariant; consumers contravariant; read-write invariant |
| Utility types | `Partial`, `Pick`, `Omit`, `Record`, `Extract`, `Exclude` transform types |

Generics are the backbone of type-safe, reusable code in TypeScript. Use them to avoid duplication and keep your types precise.
