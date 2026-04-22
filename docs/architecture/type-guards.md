# Type Guards

Type guards are expressions that narrow types at runtime. When TypeScript sees a type guard, it narrows the type of a variable within the guarded block, enabling safe access to properties and methods that exist only on the narrowed type.

## What You Will Learn

- **Type predicates** — `x is T` functions that tell the compiler a value has a specific type
- **Discriminated unions** — unions with a common discriminant property for safe narrowing
- **Exhaustiveness checking** — ensuring all union members are handled with `never`
- **`in` and `typeof` guards** — built-in narrowing with `in` and `typeof`
- **Assertion functions** — `asserts x is T` for validation that throws

## Prerequisites

You should understand TypeScript unions, interfaces, and control flow. Familiarity with `switch` and `if` statements is assumed.

---

## Type Predicates

### Concept (The "What")

A **type predicate** is a function whose return type is `value is Type`. When the function returns `true`, TypeScript narrows the parameter to that type in the calling scope. It is a user-defined type guard.

### Context (The "Why")

Without type predicates, functions that check types (e.g. `isString(x)`) return `boolean`, and the compiler does not narrow the type. With `x is string`, the compiler knows that after `if (isString(x))`, `x` is `string` in the `then` branch.

### The Code

```typescript
// type-guards-predicates.ts
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

function isNumber(value: unknown): value is number {
  return typeof value === 'number';
}

function isUser(value: unknown): value is { id: string; name: string } {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value &&
    typeof (value as any).id === 'string' &&
    typeof (value as any).name === 'string'
  );
}

function processValue(value: unknown): string {
  if (isString(value)) {
    return value.toUpperCase();
  }
  if (isNumber(value)) {
    return value.toFixed(2);
  }
  if (isUser(value)) {
    return value.name;
  }
  return 'unknown';
}

// Run
console.log(processValue('hello'));
console.log(processValue(42));
console.log(processValue({ id: '1', name: 'Alice' }));
console.log(processValue(null));
```

### The Analysis

- **`value is string`** — The return type is a type predicate. When `isString(x)` returns `true`, TypeScript narrows `x` to `string`.
- **`isUser`** — Checks for object shape. The predicate `value is { id: string; name: string }` lets you access `value.id` and `value.name` after the guard.
- **`processValue`** — Each `if` narrows `value`. In the first branch, `value` is `string`, so `toUpperCase` is valid.

---

## Discriminated Unions

### Concept (The "What")

A **discriminated union** is a union of object types that share a common property (the *discriminant*) with distinct literal values. The discriminant lets TypeScript narrow the type in `switch` or `if` without additional type predicates.

### Context (The "Why")

When each variant of a union has a unique tag (e.g. `kind: 'success'` vs `kind: 'error'`), the compiler can narrow based on that tag. You get exhaustiveness checking and autocomplete for variant-specific properties.

### The Code

```typescript
// type-guards-discriminated.ts
type Success = { kind: 'success'; data: string };
type Error = { kind: 'error'; message: string };
type Loading = { kind: 'loading' };

type Result = Success | Error | Loading;

function handleResult(result: Result): string {
  switch (result.kind) {
    case 'success':
      return result.data;
    case 'error':
      return result.message;
    case 'loading':
      return 'Loading...';
    default:
      const _exhaustive: never = result;
      return _exhaustive;
  }
}

interface Circle {
  kind: 'circle';
  radius: number;
}

interface Rectangle {
  kind: 'rectangle';
  width: number;
  height: number;
}

type Shape = Circle | Rectangle;

function area(shape: Shape): number {
  if (shape.kind === 'circle') {
    return Math.PI * shape.radius ** 2;
  }
  return shape.width * shape.height;
}

// Run
console.log(handleResult({ kind: 'success', data: 'Done' }));
console.log(handleResult({ kind: 'error', message: 'Failed' }));
console.log(area({ kind: 'circle', radius: 5 }));
console.log(area({ kind: 'rectangle', width: 4, height: 6 }));
```

### The Analysis

- **`kind`** — The discriminant. Each variant has a unique `kind` value.
- **`switch (result.kind)`** — In each `case`, TypeScript narrows `result`. In `case 'success'`, `result` is `Success`, so `result.data` exists.
- **`const _exhaustive: never = result`** — Exhaustiveness check. If you add a new variant and forget to handle it, `result` won't assign to `never`, and you get a compile error.
- **`if (shape.kind === 'circle')`** — Same narrowing with `if`. In the `else` branch, `shape` is `Rectangle`.

---

## Exhaustiveness Checking

### Concept (The "What")

**Exhaustiveness checking** ensures that every member of a union is handled. The pattern `default: const _exhaustive: never = x` causes a compile error if `x` is not `never`—i.e. if there are unhandled cases.

### Context (The "Why")

When you add a new variant to a union, it is easy to forget to handle it everywhere. Exhaustiveness checking catches this at compile time. The `never` type represents "no value," so assigning any other type to it is an error.

### The Code

```typescript
// type-guards-exhaustiveness.ts
type Event =
  | { type: 'click'; x: number; y: number }
  | { type: 'keypress'; key: string }
  | { type: 'scroll'; delta: number };

function handleEvent(event: Event): void {
  switch (event.type) {
    case 'click':
      console.log(`Clicked at (${event.x}, ${event.y})`);
      break;
    case 'keypress':
      console.log(`Key: ${event.key}`);
      break;
    case 'scroll':
      console.log(`Scrolled by ${event.delta}`);
      break;
    default:
      const _exhaustive: never = event;
      throw new Error(`Unhandled event: ${JSON.stringify(_exhaustive)}`);
  }
}

// If you add a new event type:
// type Event = ... | { type: 'resize'; width: number; height: number };
// The default branch would error: event is not assignable to never

// Run
handleEvent({ type: 'click', x: 10, y: 20 });
handleEvent({ type: 'keypress', key: 'Enter' });
```

### The Analysis

- **`never`** — The bottom type. No value has type `never`. If `event` has any remaining type after the `switch`, the assignment fails.
- **`default`** — Catches any unhandled variant. In a fully handled `switch`, `event` should be `never` here.
- **Runtime safety** — The `throw` is a fallback if an unexpected value slips through (e.g. from a type assertion).

---

## Built-in Guards: typeof and in

### Concept (The "What")

TypeScript narrows types automatically when you use `typeof x === 'string'` or `'prop' in obj`. These are built-in type guards; no custom function is needed.

### Context (The "Why")

For primitives and simple object shapes, `typeof` and `in` are concise and idiomatic. They work in conditionals and `switch` statements. Use them before writing custom type predicates.

### The Code

```typescript
// type-guards-builtin.ts
function formatValue(value: string | number | boolean | null): string {
  if (typeof value === 'string') {
    return value.trim();
  }
  if (typeof value === 'number') {
    return value.toFixed(2);
  }
  if (typeof value === 'boolean') {
    return value ? 'yes' : 'no';
  }
  return 'null';
}

interface Dog {
  bark(): void;
}

interface Cat {
  meow(): void;
}

function makeSound(animal: Dog | Cat): void {
  if ('bark' in animal) {
    animal.bark();
  } else {
    animal.meow();
  }
}

// Run
console.log(formatValue('  hello  '));
console.log(formatValue(3.14159));
makeSound({ bark: () => console.log('Woof!') });
makeSound({ meow: () => console.log('Meow!') });
```

### The Analysis

- **`typeof value === 'string'`** — Narrows `value` to `string`. TypeScript recognizes `typeof` for primitives.
- **`'bark' in animal`** — Narrows `animal` to the type that has `bark`. The `else` branch has `Cat`.
- **`in` with interfaces** — Works when one variant has a property the other lacks. Both `Dog` and `Cat` could have overlapping properties; `in` checks for presence.

---

## Assertion Functions

### Concept (The "What")

An **assertion function** has a return type of `asserts value is Type`. When the function returns (does not throw), TypeScript narrows the parameter to that type. It is used for validation that throws on failure.

### Context (The "Why")

Assertion functions combine validation and narrowing. Instead of `if (!isValid(x)) throw ...` followed by using `x`, you call `assertValid(x)` and use `x` directly after. The compiler knows that if the function returns, `x` is valid.

### The Code

```typescript
// type-guards-assertions.ts
function assert(condition: unknown): asserts condition {
  if (!condition) {
    throw new Error('Assertion failed');
  }
}

function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error(`Expected string, got ${typeof value}`);
  }
}

function assertIsDefined<T>(value: T | null | undefined): asserts value is T {
  if (value === null || value === undefined) {
    throw new Error('Value is null or undefined');
  }
}

function processInput(input: unknown): string {
  assertIsString(input);
  return input.toUpperCase();
}

function getLength(arr: string[] | null): number {
  assertIsDefined(arr);
  return arr.length;
}

// Run
console.log(processInput('hello'));
console.log(getLength(['a', 'b', 'c']));
// processInput(42);        // Throws at runtime
// getLength(null);         // Throws at runtime
```

### The Analysis

- **`asserts condition`** — If the function returns, `condition` is truthy. Used for generic assertions.
- **`asserts value is string`** — If the function returns, `value` is `string`. After `assertIsString(input)`, `input` is narrowed.
- **`asserts value is T`** — Removes `null` and `undefined` from the type. `assertIsDefined(arr)` narrows `arr` to `string[]`.

---

## Summary

| Technique | Syntax | Use Case |
|-----------|--------|----------|
| Type predicate | `x is T` | Custom guard that narrows in caller |
| Discriminated union | `kind: 'a' \| 'b'` | Union with tag for automatic narrowing |
| Exhaustiveness | `never` in default | Ensure all variants are handled |
| `typeof` | `typeof x === 'string'` | Narrow primitives |
| `in` | `'prop' in obj` | Narrow by property presence |
| Assertion function | `asserts x is T` | Validate and narrow; throws on failure |

Type guards are essential for working safely with unions and `unknown`. Use discriminated unions when you control the shape; use type predicates and assertion functions when you validate external data.
