# Decorators

Decorators are an ECMAScript feature that let you customize classes and their members in a reusable way. They use the `@decoratorName` syntax and run at class definition time to add behavior, modify functionality, or attach metadata.

!!! note "Stage 3 Decorators"
    TypeScript 5.0+ supports **Stage 3 decorators**, the standard ECMAScript proposal. They differ from the legacy `experimentalDecorators` API. Use `"target": "ES2022"` or higher and avoid `experimentalDecorators` in `tsconfig.json`.

## What You Will Learn

- **Class decorators** — wrapping or replacing classes
- **Method decorators** — wrapping methods with logging, validation, or caching
- **Property decorators** — observing or transforming properties
- **Parameter decorators** — annotating constructor or method parameters
- **Stage 3 API** — context objects, `addInitializer`, and proper typing

## Prerequisites

You should understand TypeScript classes, methods, and access modifiers. Familiarity with JavaScript's object model and prototype chain helps.

---

## Class Decorators

### Concept (The "What")

A **class decorator** receives the class constructor and can optionally return a new constructor that replaces the original. It runs when the class is defined, before any instances are created.

### Context (The "Why")

Class decorators are useful for adding mixins, sealing classes, registering metadata, or wrapping the entire class with extra behavior. Frameworks like Angular and NestJS use them for dependency injection and component metadata.

### The Code

```typescript
// decorators-class.ts
function sealed<T extends new (...args: any[]) => object>(
  constructor: T,
  context: ClassDecoratorContext
): T {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
  return constructor;
}

function reportable<T extends new (...args: any[]) => object>(
  constructor: T,
  _context: ClassDecoratorContext
) {
  return class extends constructor {
    reportingURL = 'https://example.com/report';
  };
}

@sealed
@reportable
class BugReport {
  type = 'report';
  title: string;

  constructor(title: string) {
    this.title = title;
  }
}

// Run
const bug = new BugReport('Needs dark mode');
console.log(bug.title);
console.log((bug as BugReport & { reportingURL: string }).reportingURL);
```

### The Analysis

- **`sealed`** — Receives the constructor and `ClassDecoratorContext`. `Object.seal` prevents adding or removing properties. Returns the same constructor.
- **`reportable`** — Returns a new class that extends the original. The new class adds `reportingURL`. **Decorator replacement** replaces the class.
- **`@sealed @reportable`** — Multiple decorators run bottom-to-top: `reportable` first, then `sealed`. The result is a sealed, reportable class.

---

## Method Decorators

### Concept (The "What")

A **method decorator** receives the original method and a `ClassMethodDecoratorContext`. It can return a replacement function that wraps the original. The replacement runs when the method is called.

### Context (The "Why")

Method decorators are ideal for cross-cutting concerns: logging, timing, caching, retries, or permission checks. Without decorators, you would repeat this logic in every method.

### The Code

```typescript
// decorators-method.ts
function loggedMethod(
  originalMethod: (...args: any[]) => any,
  context: ClassMethodDecoratorContext<object, (...args: any[]) => any>
) {
  const methodName = String(context.name);

  function replacementMethod(this: any, ...args: any[]) {
    console.log(`LOG: Entering method '${methodName}'.`);
    const result = originalMethod.call(this, ...args);
    console.log(`LOG: Exiting method '${methodName}'.`);
    return result;
  }

  return replacementMethod;
}

function throttle<T extends (...args: any[]) => any>(
  originalMethod: T,
  context: ClassMethodDecoratorContext<object, T>
) {
  let lastCall = 0;
  const delay = 1000;

  return function (this: any, ...args: Parameters<T>): ReturnType<T> {
    const now = Date.now();
    if (now - lastCall < delay) {
      throw new Error(`Method ${String(context.name)} called too soon`);
    }
    lastCall = now;
    return originalMethod.call(this, ...args);
  } as T;
}

class Greeter {
  greeting: string;

  constructor(greeting: string) {
    this.greeting = greeting;
  }

  @loggedMethod
  greet(): string {
    return `Hello, ${this.greeting}!`;
  }

  @throttle
  expensiveOperation(): void {
    console.log('Expensive work done');
  }
}

// Run
const g = new Greeter('World');
console.log(g.greet());
g.expensiveOperation();
// g.expensiveOperation();  // Would throw if called within 1 second
```

### The Analysis

- **`loggedMethod`** — Receives `originalMethod` and `context`. Returns a function that logs before and after calling the original. **`context.name`** — the method name.
- **`throttle`** — Tracks `lastCall` and enforces a minimum delay between calls. Uses closure to capture state.
- **`ClassMethodDecoratorContext<This, Value>`** — `This` is the type of `this`; `Value` is the method type.

---

## Property Decorators

### Concept (The "What")

A **property decorator** receives the class constructor (or prototype) and the property name. It runs when the property is defined. Unlike method decorators, it cannot replace the property descriptor directly; it returns `void`. Property decorators are used for metadata, validation setup, or observing declarations.

### Context (The "Why")

Property decorators are useful for validation frameworks (e.g. class-validator), ORM column mappings, or serialization metadata. They run at definition time, so you can collect metadata for later use.

### The Code

```typescript
// decorators-property.ts
const formatMetadataKey = Symbol('format');

function format(formatString: string) {
  return function (
    _target: object,
    context: ClassFieldDecoratorContext<object, string>
  ): void {
    if (context.private) {
      throw new Error('format cannot decorate private fields');
    }
    context.addInitializer(function (this: any) {
      const key = String(context.name);
      const metadata = (this.constructor as any).__formatMetadata ??= {};
      metadata[key] = formatString;
    });
  };
}

function getFormat(target: object, propertyKey: string): string {
  const metadata = (target.constructor as any).__formatMetadata;
  return metadata?.[propertyKey] ?? '%s';
}

class Greeter {
  @format('Hello, %s!')
  greeting: string;

  constructor(greeting: string) {
    this.greeting = greeting;
  }

  greet(): string {
    const fmt = getFormat(this, 'greeting');
    return fmt.replace('%s', this.greeting);
  }
}

// Run
const g = new Greeter('World');
console.log(g.greet());
```

### The Analysis

- **`format`** — Factory that returns a decorator. The decorator receives `_target` and `context`.
- **`context.addInitializer`** — Registers a callback that runs when the instance is constructed. Used to store metadata on the constructor.
- **`ClassFieldDecoratorContext`** — For property/field decorators. `context.private` indicates a private field.
- **Property decorators return `void`** — They cannot replace the property; they only observe or run initializers.

---

## Parameter Decorators

### Concept (The "What")

A **parameter decorator** receives the class constructor (or prototype), the member name, and the parameter index. It runs when the class is defined. Parameter decorators cannot replace the parameter; they are used for metadata or validation setup.

### Context (The "Why")

Parameter decorators often work with method decorators: the parameter decorator marks parameters as required or validated, and a method decorator performs the validation at call time. Frameworks use them for dependency injection (e.g. `@Inject()`).

### The Code

```typescript
// decorators-parameter.ts
const requiredMetadataKey = Symbol('required');

function required(
  _target: object,
  context: ClassMethodDecoratorContext<object, (...args: any[]) => any>
): void {
  // Stage 3: parameter decorators are applied differently
  // We use addInitializer to store metadata
  context.addInitializer(function (this: any) {
    const metadata = (this.constructor as any).__requiredParams ??= {};
    const methodName = String(context.name);
    metadata[methodName] = metadata[methodName] ?? [];
    metadata[methodName].push(0); // Parameter index 0
  });
}

function validate(
  target: (...args: any[]) => any,
  context: ClassMethodDecoratorContext<object, (...args: any[]) => any>
) {
  const methodName = String(context.name);

  return function (this: any, ...args: any[]) {
    const metadata = (this.constructor as any).__requiredParams?.[methodName] ?? [];
    for (const idx of metadata) {
      if (args[idx] === undefined || args[idx] === null) {
        throw new Error(`Missing required argument at index ${idx}`);
      }
    }
    return target.call(this, ...args);
  };
}

class BugReport {
  type = 'report';
  title: string;

  constructor(title: string) {
    this.title = title;
  }

  @validate
  print(@required verbose: boolean): string {
    return verbose ? `type: ${this.type}\ntitle: ${this.title}` : this.title;
  }
}

// Run
const bug = new BugReport('Needs dark mode');
console.log(bug.print(true));
// bug.print(false);  // Would work
// bug.print(undefined as any);  // Would throw
```

### The Analysis

- **`@required`** — Parameter decorator. In Stage 3, parameter decorators run before the method decorator. We use `addInitializer` to record which parameters are required.
- **`@validate`** — Method decorator that wraps the method. It reads the metadata and validates arguments before calling the original.
- **`@required verbose`** — The parameter decorator is placed before the parameter name. `context.name` is the method name; the parameter index comes from the decorator's position.

---

## addInitializer and Binding

### Concept (The "What")

**`addInitializer`** is a method on the decorator context that registers a callback. For instance members, it runs when each instance is constructed. For static members, it runs when the class is defined. It is commonly used to bind methods to `this` so they work correctly when passed as callbacks.

### Context (The "Why")

In JavaScript, passing a method as a callback (`setTimeout(obj.method, 1000)`) loses `this`. Binding in the constructor ensures the method always has the correct `this`. `addInitializer` lets decorators do this automatically.

### The Code

```typescript
// decorators-initializer.ts
function bound<T extends (...args: any[]) => any>(
  originalMethod: T,
  context: ClassMethodDecoratorContext<object, T>
) {
  const methodName = context.name;
  if (context.private) {
    throw new Error('bound cannot decorate private methods');
  }

  context.addInitializer(function (this: any) {
    this[methodName] = this[methodName].bind(this);
  });

  return originalMethod;
}

class Button {
  label: string;

  constructor(label: string) {
    this.label = label;
  }

  @bound
  handleClick(): void {
    console.log(`Clicked: ${this.label}`);
  }
}

// Run
const btn = new Button('Submit');
const handler = btn.handleClick;
handler();
```

### The Analysis

- **`context.addInitializer`** — The callback runs when the instance is constructed. It binds `this[methodName]` to `this`.
- **`return originalMethod`** — We return the same method; the initializer does the work. After construction, `btn.handleClick` is already bound.
- **`handler()`** — Without the decorator, `this` would be `undefined` in strict mode. With `@bound`, it correctly logs `Clicked: Submit`.

---

## Summary

| Decorator Type | Receives | Can Return | Use Case |
|----------------|----------|------------|----------|
| Class | `constructor`, `context` | New constructor | Sealing, mixins, metadata |
| Method | `method`, `context` | Replacement function | Logging, timing, validation |
| Property | `target`, `context` | `void` | Metadata, validation setup |
| Parameter | `target`, `context` | `void` | Mark required, inject |

**Stage 3 context object** provides: `name`, `kind`, `private`, `static`, `addInitializer`. Use `addInitializer` for constructor-time setup and binding. Avoid `experimentalDecorators`; use the new standard decorators instead.
