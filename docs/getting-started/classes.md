# Classes

Classes in TypeScript combine data (properties) and behavior (methods) into reusable blueprints. This chapter covers class syntax, inheritance, access modifiers, abstract classes, and implementing interfaces—the OOP foundations for building domain models.

## Overview

TypeScript classes are syntactic sugar over JavaScript's prototype-based inheritance. They add type annotations for properties and parameters, access modifiers (`public`, `private`, `protected`), and `readonly`. Classes implement interfaces and extend other classes, enabling polymorphism and code reuse.

## What You Will Learn

- Class syntax: properties, constructors, methods
- Inheritance with `extends`
- Access modifiers: `public`, `private`, `protected`
- Abstract classes and methods
- Implementing interfaces with `implements`

## Prerequisites

You should understand [Objects & Interfaces](objects-interfaces.md)—interfaces, type aliases, and object shapes. Basic knowledge of OOP (inheritance, encapsulation) is helpful.

---

## Class Basics

**Concept**: A class defines a blueprint. You create instances with `new`. Properties hold state; methods define behavior. The constructor runs when an instance is created.

**Context**: A `Product` class might have `id`, `name`, `price` and a method `formatPrice()`. Instances represent individual products in a catalog.

=== "The Code"

    ```typescript
    // classes-basics.ts

    class Product {
      id: number;
      name: string;
      price: number;

      constructor(id: number, name: string, price: number) {
        this.id = id;
        this.name = name;
        this.price = price;
      }

      formatPrice(): string {
        return `$${this.price.toFixed(2)}`;
      }

      get description(): string {
        return `${this.name} (${this.formatPrice()})`;
      }
    }

    const product = new Product(1, "Widget", 19.99);
    console.log(product.description);
    console.log(product.formatPrice());
    ```

=== "The Explanation"

    - **Property declarations**: `id`, `name`, `price` are typed. They can be initialized in the constructor or inline.
    - **Constructor**: Runs on `new Product(...)`. Assigns parameters to instance properties.
    - **Methods**: `formatPrice()` is an instance method. Use `this` to access properties.
    - **Getters**: `get description()` defines a computed property. Accessed as `product.description` (no parentheses).

=== "The Terminal Output"

    ```
    Widget ($19.99)
    $19.99
    ```

---

## Parameter Properties (Shorthand)

**Concept**: Parameter properties combine declaration and assignment in the constructor. Add `public`, `private`, `readonly`, or `protected` before a constructor parameter to create and initialize the property in one step.

**Context**: Reduces boilerplate when a class has many properties that are set from constructor arguments.

=== "The Code"

    ```typescript
    // classes-parameter-properties.ts

    class User {
      constructor(
        public readonly id: number,
        public name: string,
        private email: string,
        protected role: string = "user"
      ) {}
    }

    const user = new User(1, "Alice", "alice@example.com");
    console.log(user.id, user.name);
    // console.log(user.email);   // Error: 'email' is private
    // console.log(user.role);    // Error: 'role' is protected (outside subclass)
    ```

=== "The Explanation"

    - **`public readonly id`**: Creates `id` property, assigns from constructor arg, and makes it read-only.
    - **`private email`**: Property exists but is only accessible inside the class.
    - **`protected role`**: Accessible in the class and subclasses, not from outside.
    - **Default value**: `role: string = "user"` provides a default when omitted.

=== "The Terminal Output"

    ```
    1 Alice
    ```

---

## Inheritance

**Concept**: A class can extend another class. The subclass inherits all properties and methods. Use `super` to call the parent constructor and methods. Override methods by redefining them.

**Context**: An `AdminUser` extends `User` with extra permissions. A `DiscountedProduct` extends `Product` and overrides `formatPrice()` to show the discount.

=== "The Code"

    ```typescript
    // classes-inheritance.ts

    class Animal {
      constructor(public name: string) {}

      speak(): string {
        return `${this.name} makes a sound`;
      }
    }

    class Dog extends Animal {
      constructor(name: string, public breed: string) {
        super(name);  // Must call super() before using 'this'
      }

      override speak(): string {
        return `${this.name} barks`;
      }

      fetch(): string {
        return `${this.name} fetches the ball`;
      }
    }

    const dog = new Dog("Rex", "Labrador");
    console.log(dog.speak());
    console.log(dog.fetch());
    console.log(dog.breed);
    ```

=== "The Explanation"

    - **`extends Animal`**: `Dog` inherits `name` and `speak()`. Add `super(name)` in the constructor to pass args to the parent.
    - **`super(name)`**: Must be called before accessing `this` in the subclass constructor.
    - **`override speak()`**: Explicitly overrides the parent method. TypeScript 5.0+ requires `override` when overriding (with `noImplicitOverride`).
    - **New methods**: `fetch()` exists only on `Dog`, not on `Animal`.

=== "The Terminal Output"

    ```
    Rex barks
    Rex fetches the ball
    Labrador
    ```

---

## Access Modifiers

**Concept**: `public`, `private`, and `protected` control visibility. `public` (default) is accessible everywhere. `private` is class-only. `protected` is class and subclasses.

**Context**: Encapsulate internal state. A `BankAccount` might have `private balance` and expose only `deposit()` and `withdraw()`.

=== "The Code"

    ```typescript
    // classes-access-modifiers.ts

    class BankAccount {
      private balance: number = 0;

      constructor(public readonly accountId: string) {}

      deposit(amount: number): void {
        if (amount <= 0) throw new Error("Amount must be positive");
        this.balance += amount;
      }

      withdraw(amount: number): boolean {
        if (amount <= 0 || amount > this.balance) return false;
        this.balance -= amount;
        return true;
      }

      getBalance(): number {
        return this.balance;
      }
    }

    const account = new BankAccount("acc-001");
    account.deposit(100);
    console.log(account.withdraw(30));
    console.log(account.getBalance());
    ```

=== "The Explanation"

    - **`private balance`**: Only `BankAccount` methods can read or write it. External code cannot access `account.balance`.
    - **`public readonly accountId`**: Readable everywhere, never reassignable.
    - **Encapsulation**: State is protected; behavior is exposed through methods. Enables validation and invariants.

=== "The Terminal Output"

    ```
    true
    70
    ```

---

## Abstract Classes

**Concept**: An abstract class cannot be instantiated directly. It defines a template that subclasses must implement. Abstract methods have no body; subclasses must provide the implementation.

**Context**: A `Shape` abstract class defines `area()` as abstract. `Circle` and `Rectangle` extend it and implement `area()` with their own formulas.

=== "The Code"

    ```typescript
    // classes-abstract.ts

    abstract class Shape {
      constructor(public readonly name: string) {}

      abstract area(): number;

      describe(): string {
        return `${this.name} with area ${this.area()}`;
      }
    }

    class Circle extends Shape {
      constructor(name: string, public radius: number) {
        super(name);
      }

      override area(): number {
        return Math.PI * this.radius ** 2;
      }
    }

    class Rectangle extends Shape {
      constructor(name: string, public width: number, public height: number) {
        super(name);
      }

      override area(): number {
        return this.width * this.height;
      }
    }

    const circle = new Circle("Small Circle", 5);
    const rect = new Rectangle("Square", 4, 4);
    console.log(circle.describe());
    console.log(rect.describe());
    ```

=== "The Explanation"

    - **`abstract class Shape`**: Cannot do `new Shape()`. Must extend it.
    - **`abstract area()`**: No implementation. Every concrete subclass must implement it.
    - **`describe()`**: Has a body. Uses `area()` which subclasses implement. Template method pattern.
    - **Polymorphism**: `circle` and `rect` are both `Shape`. Can be stored in `Shape[]` and processed uniformly.

=== "The Terminal Output"

    ```
    Small Circle with area 78.53981633974483
    Square with area 16
    ```

---

## Implementing Interfaces

**Concept**: A class can implement one or more interfaces with `implements`. The class must have all properties and methods the interface requires. Interfaces describe contracts; classes provide implementations.

**Context**: An `EmailService` and `SmsService` both implement `NotificationService`. Code that depends on the interface can use either implementation.

=== "The Code"

    ```typescript
    // classes-implements.ts

    interface NotificationService {
      send(to: string, message: string): Promise<boolean>;
    }

    class EmailService implements NotificationService {
      async send(to: string, message: string): Promise<boolean> {
        console.log(`Email to ${to}: ${message}`);
        return true;
      }
    }

    class SmsService implements NotificationService {
      async send(to: string, message: string): Promise<boolean> {
        console.log(`SMS to ${to}: ${message}`);
        return true;
      }
    }

    async function notify(service: NotificationService, to: string, msg: string) {
      await service.send(to, msg);
    }

    const email = new EmailService();
    const sms = new SmsService();
    await notify(email, "user@example.com", "Hello!");
    await notify(sms, "+1234567890", "Hello!");
    ```

=== "The Explanation"

    - **`implements NotificationService`**: Class must have `send(to, message)` returning `Promise<boolean>`.
    - **Dependency injection**: `notify(service, ...)` accepts any `NotificationService`. Pass `EmailService` or `SmsService`.
    - **Polymorphism**: Both services satisfy the interface. Swap implementations without changing `notify`.
    - **Multiple interfaces**: A class can implement several: `implements A, B`.

=== "The Terminal Output"

    ```
    Email to user@example.com: Hello!
    SMS to +1234567890: Hello!
    ```

---

## Summary Table

| Feature | Syntax | Use Case |
|---------|--------|----------|
| Property | `name: string` | Instance state |
| Constructor | `constructor(...)` | Initialization |
| Parameter property | `constructor(public x: number)` | Shorthand init |
| Method | `foo(): void` | Instance behavior |
| Getter | `get x(): T` | Computed property |
| `public` | default | Accessible everywhere |
| `private` | class only | Encapsulation |
| `protected` | class + subclasses | Extensible internals |
| `extends` | `class B extends A` | Inheritance |
| `abstract` | `abstract class` / `abstract method` | Template for subclasses |
| `implements` | `implements I` | Interface contract |

!!! note "`override` Keyword"
    In TypeScript 5.0+, use `override` when overriding a parent method. Enables `noImplicitOverride` to catch mistakes.

!!! abstract "Composition vs Inheritance"
    Prefer composition (has-a) over inheritance (is-a) when possible. Use interfaces and dependency injection for flexibility.

---

## Next Steps

Learn how to organize code across files with [Modules](modules.md)—ES modules, import/export, and module resolution.
