# Advanced Types

This chapter explores TypeScript's most powerful type-level features: union types, intersection types, conditional types, mapped types, and template literal types. These constructs let you express complex relationships between types and build reusable type machinery.

## What You Will Learn

- **Union types** — combining types with "or" semantics
- **Intersection types** — combining types with "and" semantics
- **Conditional types** — types that branch like `if`/`else`
- **Mapped types** — transforming object types programmatically
- **Template literal types** — string types built from templates

## Prerequisites

You should be comfortable with basic TypeScript: interfaces, type aliases, generics, and function signatures. Familiarity with JavaScript's object model and string manipulation will help.

---

## Union Types

### Concept (The "What")

A **union type** represents a value that can be one of several types. Think of it as "this value is *either* type A *or* type B." TypeScript will only allow operations that are valid for *all* members of the union.

### Context (The "Why")

In real applications, data often comes in multiple shapes: a user might be logged in or anonymous, an API response might succeed or fail, a button might be primary or secondary. Union types model these alternatives precisely and give you exhaustiveness checking when you handle each case.

### The Code

```typescript
// advanced-types-union.ts
type Status = 'pending' | 'approved' | 'rejected';

interface PendingRequest {
  status: 'pending';
  submittedAt: Date;
}

interface ApprovedRequest {
  status: 'approved';
  approvedAt: Date;
  approvedBy: string;
}

interface RejectedRequest {
  status: 'rejected';
  rejectedAt: Date;
  reason: string;
}

type Request = PendingRequest | ApprovedRequest | RejectedRequest;

function getRequestMessage(request: Request): string {
  switch (request.status) {
    case 'pending':
      return `Submitted at ${request.submittedAt.toISOString()}`;
    case 'approved':
      return `Approved by ${request.approvedBy} at ${request.approvedAt.toISOString()}`;
    case 'rejected':
      return `Rejected: ${request.reason}`;
    default:
      const _exhaustive: never = request;
      return _exhaustive;
  }
}

// Run
const pending: Request = { status: 'pending', submittedAt: new Date() };
const approved: Request = {
  status: 'approved',
  approvedAt: new Date(),
  approvedBy: 'admin',
};
console.log(getRequestMessage(pending));
console.log(getRequestMessage(approved));
```

### The Analysis

- **`Status`** — A union of string literals. The value must be exactly one of these strings.
- **`Request`** — A union of three interfaces. Each has a `status` field that acts as a *discriminant*.
- **`getRequestMessage`** — The `switch` narrows the type in each branch. In `case 'approved'`, TypeScript knows `request` is `ApprovedRequest`, so `request.approvedBy` is valid.
- **`const _exhaustive: never = request`** — Exhaustiveness check. If a new status is added and not handled, `request` won't assign to `never`, and you get a compile error.

---

## Intersection Types

### Concept (The "What")

An **intersection type** combines multiple types into one. A value of type `A & B` has *all* properties of `A` and *all* properties of `B`. Think "this value is *both* type A *and* type B."

### Context (The "Why")

Intersections are ideal for mixins, extending interfaces without inheritance, and composing small pieces into larger types. They avoid deep inheritance hierarchies and keep types modular.

### The Code

```typescript
// advanced-types-intersection.ts
interface Identifiable {
  id: string;
}

interface Timestamped {
  createdAt: Date;
  updatedAt: Date;
}

interface Auditable {
  createdBy: string;
  updatedBy: string;
}

type BlogPost = Identifiable & Timestamped & Auditable & {
  title: string;
  content: string;
};

function createPost(
  id: string,
  title: string,
  content: string,
  userId: string
): BlogPost {
  const now = new Date();
  return {
    id,
    title,
    content,
    createdAt: now,
    updatedAt: now,
    createdBy: userId,
    updatedBy: userId,
  };
}

const post = createPost('1', 'Hello', 'World', 'user-1');
console.log(post.id, post.title, post.createdAt, post.createdBy);
```

### The Analysis

- **`Identifiable & Timestamped & Auditable`** — Each interface contributes its properties. The result has `id`, `createdAt`, `updatedAt`, `createdBy`, and `updatedBy`.
- **`& { title: string; content: string }`** — Inline object type in the intersection.
- **`createPost`** — Must return an object that satisfies all intersected types. Missing any property causes a compile error.

---

## Conditional Types

### Concept (The "What")

A **conditional type** selects one of two types based on a condition, like a ternary at the type level: `T extends U ? X : Y`. If `T` is assignable to `U`, the result is `X`; otherwise, it is `Y`.

### Context (The "Why")

Conditional types power advanced utilities: extracting function return types, flattening arrays, resolving promise types, and building type-safe APIs that adapt to their inputs.

### The Code

```typescript
// advanced-types-conditional.ts
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;   // true
type B = IsString<number>;   // false

type Flatten<T> = T extends (infer U)[] ? U : T;

type C = Flatten<string[]>;  // string
type D = Flatten<number>;   // number

type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type E = UnwrapPromise<Promise<number>>;  // number
type F = UnwrapPromise<string>;          // string

// Practical: extract return type of a function
type ReturnTypeOf<T> = T extends (...args: never[]) => infer R ? R : never;

function greet(): string {
  return 'Hello';
}

type GreetReturn = ReturnTypeOf<typeof greet>;  // string

// Run
console.log(greet());
```

### The Analysis

- **`IsString<T>`** — `T extends string` checks assignability. For `string`, it's true; for `number`, false.
- **`Flatten<T>`** — `T extends (infer U)[]` matches array types. `infer U` captures the element type. Non-arrays pass through as `T`.
- **`UnwrapPromise<T>`** — Same pattern for `Promise<infer U>`.
- **`ReturnTypeOf<T>`** — Matches function types and infers the return type `R`. `never[]` for args accepts any function.

---

## Mapped Types

### Concept (The "What")

A **mapped type** iterates over the keys of an existing type and produces a new type. The syntax `{ [K in keyof T]: ... }` means "for each key K in T, produce a property with this value type."

### Context (The "Why")

Mapped types automate repetitive type transformations: making all properties optional, readonly, or nullable; picking a subset of keys; or converting keys to getters. They keep your types DRY and consistent.

### The Code

```typescript
// advanced-types-mapped.ts
interface User {
  id: string;
  name: string;
  email: string;
}

type PartialUser = {
  [K in keyof User]?: User[K];
};

type ReadonlyUser = {
  readonly [K in keyof User]: User[K];
};

type NullableUser = {
  [K in keyof User]: User[K] | null;
};

// Generic versions
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

const partial: PartialUser = { name: 'Alice' };
const readonlyUser: ReadonlyUser = {
  id: '1',
  name: 'Bob',
  email: 'bob@example.com',
};
// readonlyUser.name = 'Charlie';  // Error: Cannot assign to 'name'

console.log(partial, readonlyUser);
```

### The Analysis

- **`[K in keyof User]`** — Iterates over `'id' | 'name' | 'email'`. `K` is each key in turn.
- **`User[K]`** — Indexed access type: the type of the property at key `K`.
- **`?`** — Makes each property optional in `PartialUser`.
- **`readonly`** — Makes each property readonly in `ReadonlyUser`.
- **`MyPartial<T>`** — Generic mapped type; works for any object type.

---

## Template Literal Types

### Concept (The "What")

**Template literal types** build string types using template literal syntax. You can combine string literals and type variables to produce new string types, such as `get${Capitalize<Key>}` or `on${Event}Change`.

### Context (The "Why")

Template literal types enable type-safe event handlers, CSS class names, API route builders, and i18n keys. They turn string concatenation patterns into compile-time guarantees.

### The Code

```typescript
// advanced-types-template-literal.ts
type EventName = 'click' | 'focus' | 'blur';
type EventHandler = `on${Capitalize<EventName>}`;
// "onClick" | "onFocus" | "onBlur"

type Color = 'red' | 'blue';
type Size = 'sm' | 'md' | 'lg';
type ButtonVariant = `${Color}-${Size}`;
// "red-sm" | "red-md" | "red-lg" | "blue-sm" | "blue-md" | "blue-lg"

type GetterName<T extends string> = `get${Capitalize<T>}`;
type IdGetter = GetterName<'id'>;   // "getId"
type NameGetter = GetterName<'name'>; // "getName"

interface ApiRoutes {
  user: '/api/user';
  post: '/api/post';
  comment: '/api/comment';
}

type ApiRoute = ApiRoutes[keyof ApiRoutes];
type ApiMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type ApiKey = `${ApiMethod} ${ApiRoute}`;
// "GET /api/user" | "POST /api/user" | ... etc.

// Run
const handler: EventHandler = 'onClick';
const variant: ButtonVariant = 'red-md';
console.log(handler, variant);
```

### The Analysis

- **`on${Capitalize<EventName>}`** — `Capitalize` is a built-in utility. Each event name is capitalized and prefixed with `"on"`.
- **`${Color}-${Size}`** — Cartesian product of two unions. Every combination of color and size is produced.
- **`GetterName<T>`** — Generic template literal type. `Capitalize<T>` uppercases the first letter.
- **`ApiKey`** — Combines `ApiMethod` and `ApiRoute` into full API key strings.

---

## Putting It All Together

### The Code

```typescript
// advanced-types-combined.ts
type Primitive = string | number | boolean;

type ToStringKey<T> = T extends string ? T : `${T}`;

type DeepPartial<T> = T extends Primitive
  ? T
  : T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

interface Config {
  theme: string;
  settings: {
    fontSize: number;
    darkMode: boolean;
  };
}

type PartialConfig = DeepPartial<Config>;
// { theme?: string; settings?: { fontSize?: number; darkMode?: boolean } }

const config: PartialConfig = {
  settings: { fontSize: 14 },
};
console.log(config);
```

### The Analysis

- **`DeepPartial<T>`** — Conditional type: if `T` is a primitive, return `T`; if it's an object, recursively make each property optional with a mapped type.
- **`T extends object`** — In TypeScript, `object` excludes primitives, so we safely iterate with `keyof T`.
- **`DeepPartial<T[K]>`** — Recursive application for nested objects.

---

## Summary

| Feature | Syntax | Use Case |
|---------|--------|----------|
| Union | `A \| B` | Values that can be one of several types |
| Intersection | `A & B` | Values that have all properties of both |
| Conditional | `T extends U ? X : Y` | Type-level branching |
| Mapped | `{ [K in keyof T]: ... }` | Transform object types |
| Template literal | `` `on${Event}` `` | Build string types from templates |

These constructs form the foundation of TypeScript's type system. Master them to build robust, reusable type utilities and APIs.
