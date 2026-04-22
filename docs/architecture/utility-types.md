# Utility Types

TypeScript's built-in utility types transform existing types into new ones. They use conditional types, mapped types, and key manipulation to produce types that would be tedious to write by hand. This chapter covers the most commonly used utilities and how to combine them.

## What You Will Learn

- **`Partial` and `Required`** — making properties optional or required
- **`Pick` and `Omit`** — selecting or excluding keys
- **`Record`** — building object types from key and value types
- **`Exclude` and `Extract`** — filtering union members
- **`NonNullable`, `ReturnType`, `Parameters`** — working with nullability and functions
- **`Awaited`** — unwrapping promises
- **Combining utilities** — building complex types from simple ones

## Prerequisites

You should understand TypeScript interfaces, type aliases, generics, and mapped types. Familiarity with `keyof` and indexed access types helps.

---

## Partial and Required

### Concept (The "What")

**`Partial<T>`** makes every property of `T` optional. **`Required<T>`** makes every property required, removing optionality and the `undefined` from optional properties.

### Context (The "Why")

When creating objects incrementally (e.g. form inputs, configuration builders), you need a type where all properties are optional. When consuming configuration, you may want to require every field. These utilities automate that.

### The Code

```typescript
// utility-types-partial-required.ts
interface User {
  id: string;
  name: string;
  email: string;
}

type PartialUser = Partial<User>;
type RequiredUser = Required<PartialUser>;

function createUser(overrides: Partial<User>): User {
  return {
    id: overrides.id ?? 'unknown',
    name: overrides.name ?? 'Anonymous',
    email: overrides.email ?? 'noreply@example.com',
  };
}

const user1 = createUser({ name: 'Alice' });
const user2 = createUser({ id: '1', name: 'Bob', email: 'bob@example.com' });

console.log(user1, user2);
```

### The Analysis

- **`Partial<User>`** — `{ id?: string; name?: string; email?: string }`. Each property becomes optional.
- **`Required<Partial<User>>`** — Back to `User`. `Required` is the inverse of `Partial`.
- **`createUser(overrides)`** — Accepts any subset of `User`. Uses nullish coalescing for defaults.

---

## Pick and Omit

### Concept (The "What")

**`Pick<T, K>`** creates a type with only the keys in `K` from `T`. **`Omit<T, K>`** creates a type with all keys from `T` except those in `K`.

### Context (The "Why"))

When you need a subset of an interface (e.g. for API responses, form data, or view models), `Pick` and `Omit` keep types DRY. They avoid duplicating property definitions.

### The Code

```typescript
// utility-types-pick-omit.ts
interface Product {
  id: string;
  name: string;
  price: number;
  description: string;
  createdAt: Date;
}

type ProductSummary = Pick<Product, 'id' | 'name' | 'price'>;
type ProductCreate = Omit<Product, 'id' | 'createdAt'>;

const summary: ProductSummary = {
  id: '1',
  name: 'Widget',
  price: 9.99,
};

const toCreate: ProductCreate = {
  name: 'Gadget',
  price: 19.99,
  description: 'A useful gadget',
};

console.log(summary, toCreate);
```

### The Analysis

- **`Pick<Product, 'id' | 'name' | 'price'>`** — `{ id: string; name: string; price: number }`. Only those three keys.
- **`Omit<Product, 'id' | 'createdAt'>`** — `{ name: string; price: number; description: string }`. All keys except `id` and `createdAt`.
- **`Omit` vs `Pick`** — Use `Pick` when the subset is small; use `Omit` when you exclude a few keys from a large type.

---

## Record

### Concept (The "What")

**`Record<K, V>`** creates an object type whose keys are of type `K` and whose values are of type `V`. `K` is typically a union of string literals.

### Context (The "Why")

`Record` is useful for dictionaries, lookup tables, and mappings. It ensures every key in `K` has a value and that all values share the same type.

### The Code

```typescript
// utility-types-record.ts
type Status = 'pending' | 'approved' | 'rejected';

type StatusConfig = Record<Status, { color: string; label: string }>;

const config: StatusConfig = {
  pending: { color: 'yellow', label: 'Pending' },
  approved: { color: 'green', label: 'Approved' },
  rejected: { color: 'red', label: 'Rejected' },
};

type Page = 'home' | 'about' | 'contact';
type PageHandlers = Record<Page, () => void>;

const handlers: PageHandlers = {
  home: () => console.log('Home'),
  about: () => console.log('About'),
  contact: () => console.log('Contact'),
};

console.log(config.approved);
handlers.home();
```

### The Analysis

- **`Record<Status, { color: string; label: string }>`** — Object with keys `pending`, `approved`, `rejected` and values of the config shape. Missing a key causes a compile error.
- **`Record<string, T>`** — Generic dictionary: `{ [key: string]: T }`. Use when keys are dynamic.

---

## Exclude and Extract

### Concept (The "What")

**`Exclude<T, U>`** removes from `T` all members assignable to `U`. **`Extract<T, U>`** keeps only the members of `T` assignable to `U`.
### Context (The "Why")

When working with unions, you often need to filter: remove `null`/`undefined`, keep only string types, or exclude certain event types. `Exclude` and `Extract` do this at the type level.

### The Code

```typescript
// utility-types-exclude-extract.ts
type AllEvents = 'click' | 'scroll' | 'keypress' | 'resize';
type MouseEvents = Exclude<AllEvents, 'keypress'>;
type KeyEvents = Extract<AllEvents, 'keypress'>;

type WithNull = string | number | null;
type WithoutNull = Exclude<WithNull, null>;

type FunctionTypes = string | number | (() => void) | boolean;
type OnlyFunctions = Extract<FunctionTypes, (...args: any[]) => any>;

function handleMouseEvent(event: MouseEvents): void {
  console.log(event);
}

function handleKeyEvent(event: KeyEvents): void {
  console.log(event);
}

handleMouseEvent('click');
handleKeyEvent('keypress');
```

### The Analysis

- **`Exclude<AllEvents, 'keypress'>`** — `'click' | 'scroll' | 'resize'`. Removes `'keypress'`.
- **`Extract<AllEvents, 'keypress'>`** — `'keypress'`. Keeps only the matching member.
- **`Extract<FunctionTypes, (...args: any[]) => any>`** — Extracts function types from a union. Uses the function signature as the filter.

---

## NonNullable, ReturnType, Parameters

### Concept (The "What")

**`NonNullable<T>`** removes `null` and `undefined` from `T`. **`ReturnType<T>`** extracts the return type of a function type. **`Parameters<T>`** extracts the parameter tuple of a function type.

### Context (The "Why")

When you have a function type and need its return or parameter types—for wrappers, mocks, or type-safe event handlers—these utilities extract them without duplicating the signature.

### The Code

```typescript
// utility-types-nonnullable-return-parameters.ts
type MaybeString = string | null | undefined;
type DefiniteString = NonNullable<MaybeString>;

function fetchUser(id: string): Promise<{ id: string; name: string }> {
  return Promise.resolve({ id, name: 'Alice' });
}

type User = Awaited<ReturnType<typeof fetchUser>>;

function createHandler(fn: (x: number) => string) {
  const handler = (...args: Parameters<typeof fn>) => {
    return fn(...args);
  };
  return handler;
}

const handler = createHandler((x) => String(x));
console.log(handler(42));
```

### The Analysis

- **`NonNullable<MaybeString>`** — `string`. Removes `null` and `undefined`.
- **`ReturnType<typeof fetchUser>`** — `Promise<{ id: string; name: string }>`. Use `Awaited` to unwrap the promise.
- **`Parameters<typeof fn>`** — `[x: number]`. The parameter tuple. Spread it into a new function.

---

## Awaited

### Concept (The "What")

**`Awaited<T>`** recursively unwraps `Promise` types. For `Promise<X>`, it yields `X`. For nested promises like `Promise<Promise<X>>`, it yields `X`.

### Context (The "Why")

Async functions return `Promise<T>`. When you need the resolved type (e.g. for state, props, or return values), `Awaited` extracts it. It also handles `PromiseLike` and nested promises.

### The Code

```typescript
// utility-types-awaited.ts
async function fetchData(): Promise<{ items: string[] }> {
  return { items: ['a', 'b', 'c'] };
}

type FetchedData = Awaited<ReturnType<typeof fetchData>>;

async function main(): Promise<void> {
  const data: FetchedData = await fetchData();
  console.log(data.items);
}

main();
```

### The Analysis

- **`ReturnType<typeof fetchData>`** — `Promise<{ items: string[] }>`.
- **`Awaited<...>`** — `{ items: string[] }`. Unwraps the promise.
- **`Awaited`** — Handles `Promise<Promise<T>>` by recursing. Standard in TypeScript 4.5+.

---

## Combining Utilities

### Concept (The "What")

Utility types compose. You can write `Partial<Pick<T, K>>`, `Omit<Required<T>, K>`, or `Record<K, Awaited<ReturnType<F>>>` to build complex types from simple ones.

### Context (The "Why")

Real-world types often need multiple transformations: optional updates, partial picks, or derived types from function signatures. Composing utilities keeps the type logic declarative and maintainable.

### The Code

```typescript
// utility-types-combined.ts
interface Article {
  id: string;
  title: string;
  content: string;
  authorId: string;
  publishedAt: Date;
}

type ArticleUpdate = Partial<Omit<Article, 'id'>>;

type ArticlePreview = Pick<Article, 'id' | 'title'> & {
  excerpt: string;
};

function getArticle(): Promise<Article> {
  return Promise.resolve({
    id: '1',
    title: 'Hello',
    content: 'World',
    authorId: 'a1',
    publishedAt: new Date(),
  });
}

type ArticleFromApi = Awaited<ReturnType<typeof getArticle>>;

const update: ArticleUpdate = { title: 'Updated Title' };
const preview: ArticlePreview = {
  id: '1',
  title: 'Hello',
  excerpt: 'World...',
};

console.log(update, preview);
```

### The Analysis

- **`Partial<Omit<Article, 'id'>>`** — All properties except `id`, each optional. Ideal for update payloads.
- **`Pick<Article, 'id' | 'title'> & { excerpt: string }`** — Intersection adds `excerpt` to the picked type.
- **`Awaited<ReturnType<typeof getArticle>>`** — The resolved type of the async function. Matches `Article`.

---

## Summary

| Utility | Purpose |
|---------|---------|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required |
| `Pick<T, K>` | Keep only keys in `K` |
| `Omit<T, K>` | Remove keys in `K` |
| `Record<K, V>` | Object with keys `K` and values `V` |
| `Exclude<T, U>` | Remove from `T` members assignable to `U` |
| `Extract<T, U>` | Keep in `T` only members assignable to `U` |
| `NonNullable<T>` | Remove `null` and `undefined` |
| `ReturnType<T>` | Return type of function `T` |
| `Parameters<T>` | Parameter tuple of function `T` |
| `Awaited<T>` | Unwrap `Promise` (and nested promises) |

These utilities form the foundation of type-level programming in TypeScript. Compose them to avoid duplication and keep types aligned with your runtime logic.
