# Branded Types

Branded types (nominal types) add a compile-time "brand" to primitive or structural types so TypeScript treats them as distinct even when their runtime representation is identical. This prevents mixing values that should not be interchangeable, such as user IDs and order IDs.

## What You Will Learn

- **Nominal typing** — distinguishing types by brand, not structure
- **Branded primitives** — branding strings and numbers
- **Type safety patterns** — validation functions and safe conversions
- **Flavored types** — lightweight branding with optional compatibility

## Prerequisites

You should understand TypeScript's structural typing, type aliases, and generics.

---

## Nominal Typing in a Structural World

### Concept (The "What")

**Nominal typing** means two types are different if they have different names. TypeScript uses **structural typing**: `{ id: string }` and `{ id: string }` are the same. Branded types simulate nominal typing by adding a phantom property that exists only at the type level.

### Context (The "Why")

A `UserId` and an `OrderId` might both be strings, but passing one where the other is expected is a bug. Structural typing cannot distinguish them. Branded types enforce the distinction at compile time with zero runtime cost.

=== "The Code"

    ```typescript
    // docs/advanced/examples/branded-types-nominal.ts
    declare const userIdBrand: unique symbol;
    declare const orderIdBrand: unique symbol;

    type UserId = string & { readonly __brand: typeof userIdBrand };
    type OrderId = string & { readonly __brand: typeof orderIdBrand };

    function createUserId(id: string): UserId {
      return id as UserId;
    }

    function createOrderId(id: string): OrderId {
      return id as OrderId;
    }

    interface User {
      id: UserId;
      name: string;
    }

    interface Order {
      id: OrderId;
      userId: UserId;
      total: number;
    }

    function getOrderUser(order: Order): UserId {
      return order.userId;
    }

    const uid = createUserId('user-123');
    const oid = createOrderId('order-456');
    const user: User = { id: uid, name: 'Alice' };
    const order: Order = { id: oid, userId: uid, total: 99 };
    console.log(getOrderUser(order), user.id);
    ```

=== "The Explanation"

    - **`string & { readonly __brand: typeof userIdBrand }`** — Intersection of `string` with an object type. At runtime it is still a string; the brand exists only in the type system.
    - **`unique symbol`** — Each symbol is globally unique. Ensures `UserId` and `OrderId` cannot be confused.
    - **`createUserId`** — The only way to create a branded value from a raw string. Encapsulates the assertion.
    - **`getOrderUser`** — Returns `UserId`. Passing `order.id` (an `OrderId`) would fail; the compiler enforces the brand.

    Run with: `npx tsx docs/advanced/examples/branded-types-nominal.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/branded-types-nominal.ts
    user-123 user-123
    ```

---

## Branded Primitives

### Concept (The "What")

**Branded primitives** apply the branding pattern to strings and numbers. The brand is a phantom property; the value behaves like the primitive at runtime.

### Context (The "Why")

Common use cases: email addresses (validated format), percentages (0–100), non-empty strings. Branding ensures only validated values flow through the system.

=== "The Code"

    ```typescript
    // docs/advanced/examples/branded-types-primitives.ts
    declare const emailBrand: unique symbol;
    declare const percentBrand: unique symbol;

    type Email = string & { readonly __brand: typeof emailBrand };
    type Percent = number & { readonly __brand: typeof percentBrand };

    function createEmail(value: string): Email {
      const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!regex.test(value)) throw new Error('Invalid email');
      return value as Email;
    }

    function createPercent(value: number): Percent {
      if (value < 0 || value > 100) throw new Error('Percent must be 0-100');
      return value as Percent;
    }

    function sendEmail(to: Email, subject: string): void {
      console.log(`Sending to ${to}: ${subject}`);
    }

    const email = createEmail('alice@example.com');
    const pct = createPercent(75);
    sendEmail(email, 'Hello');
    console.log(`${pct}%`);
    ```

=== "The Explanation"

    - **`createEmail`** — Validates the string format before branding. Only valid emails become `Email`.
    - **`createPercent`** — Validates the range. Only 0–100 become `Percent`.
    - **`sendEmail(to: Email, ...)`** — Accepts only branded values. Raw strings are rejected.
    - **Runtime** — `email` and `pct` are still `string` and `number`; the brand is erased at compile time.

    Run with: `npx tsx docs/advanced/examples/branded-types-primitives.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/branded-types-primitives.ts
    Sending to alice@example.com: Hello
    75%
    ```

---

## Flavored Types

### Concept (The "What")

**Flavored types** use an optional phantom property. They are assignable to their underlying type but not vice versa. Useful when you want to distinguish types in some contexts but allow passing them to functions expecting the base type.

### Context (The "Why")

Sometimes you need nominal distinction without strict isolation. A `Meters` type might be used where `number` is expected in a generic math function.

=== "The Code"

    ```typescript
    // docs/advanced/examples/branded-types-flavored.ts
    type Meters = number & { readonly __brand?: 'Meters' };
    type Seconds = number & { readonly __brand?: 'Seconds' };

    function meters(m: number): Meters {
      return m as Meters;
    }

    function seconds(s: number): Seconds {
      return s as Seconds;
    }

    function addMeters(a: Meters, b: Meters): Meters {
      return (a + b) as Meters;
    }

    function double(n: number): number {
      return n * 2;
    }

    const m1 = meters(10);
    const m2 = meters(20);
    const sum = addMeters(m1, m2);
    const doubled = double(m1);  // Meters assignable to number
    // addMeters(m1, seconds(10));  // Error: Seconds not assignable to Meters
    console.log(sum, doubled);
    ```

=== "The Explanation"

    - **`__brand?: 'Meters'`** — Optional property. The type is still `number` plus a phantom. Assignable to `number`.
    - **`double(m1)`** — `Meters` is assignable to `number` because the brand is optional.
    - **`addMeters(meters(5), seconds(10))`** — Would fail: `Seconds` is not assignable to `Meters`.

    Run with: `npx tsx docs/advanced/examples/branded-types-flavored.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/branded-types-flavored.ts
    30 20
    ```

---

## Summary

| Pattern | Use Case |
|---------|----------|
| Branded with unique symbol | Strong nominal distinction (UserId vs OrderId) |
| Branded primitives | Validated strings, constrained numbers |
| Flavored types | Distinction with base-type assignability |

Branded types add nominal typing to TypeScript's structural system. Use them to prevent mixing domain values that share the same representation but have different meanings.
