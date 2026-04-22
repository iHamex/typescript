# Builder Pattern

The builder pattern provides a fluent API for constructing complex objects step by step.

## What You Will Learn

- Fluent APIs and method chaining
- Type-safe builders with step enforcement
- Generic builders

## Prerequisites

You should understand classes, interfaces, and generics.

---

## Fluent APIs

### Concept (The "What")

A fluent API returns `this` from methods so calls can be chained: `obj.a().b().c()`.

### Context (The "Why")

Fluent APIs improve readability. Instead of multiple statements, you express the construction as a single chain.

=== "The Code"

    ```typescript
    // docs/advanced/examples/builder-fluent.ts
    class QueryBuilder {
      private query: string[] = [];

      select(...fields: string[]): this {
        this.query.push(`SELECT ${fields.join(', ')}`);
        return this;
      }

      from(table: string): this {
        this.query.push(`FROM ${table}`);
        return this;
      }

      build(): string {
        return this.query.join(' ');
      }
    }

    const sql = new QueryBuilder().select('id', 'name').from('users').build();
    console.log(sql);
    ```

=== "The Explanation"

    - **`this`** — Enables chaining. **`build()`** — Terminal method.

    Run with: `npx tsx docs/advanced/examples/builder-fluent.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/builder-fluent.ts
    SELECT id, name FROM users
    ```

---

## Type-Safe Builder

### Concept (The "What")

Different interfaces per step. Only valid methods available at each step.

### Context (The "Why")

Prevents invalid sequences. You cannot call `build()` before `from()`, or `from()` twice. The type system guides the user.

=== "The Code"

    ```typescript
    // docs/advanced/examples/builder-typed.ts
    interface BuilderSelect {
      select(...f: string[]): BuilderFrom;
    }
    interface BuilderFrom {
      from(t: string): BuilderWhere;
    }
    interface BuilderWhere {
      where(c: string): BuilderComplete;
      build(): string;
    }
    interface BuilderComplete {
      build(): string;
    }

    class TypedQueryBuilder
      implements BuilderSelect, BuilderFrom, BuilderWhere, BuilderComplete
    {
      private query: string[] = [];
      select(...f: string[]): BuilderFrom {
        this.query.push(`SELECT ${f.join(', ')}`);
        return this;
      }
      from(t: string): BuilderWhere {
        this.query.push(`FROM ${t}`);
        return this;
      }
      where(c: string): BuilderComplete {
        this.query.push(`WHERE ${c}`);
        return this;
      }
      build(): string {
        return this.query.join(' ');
      }
    }

    const sql2 = new TypedQueryBuilder()
      .select('id')
      .from('users')
      .where('1=1')
      .build();
    console.log(sql2);
    ```

=== "The Explanation"

    - Return types guide the user through valid sequences.
    - **`BuilderSelect`** — Only `select` available. **`BuilderFrom`** — Only `from`. And so on.

    Run with: `npx tsx docs/advanced/examples/builder-typed.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/builder-typed.ts
    SELECT id FROM users WHERE 1=1
    ```

---

## Generic Builder

### Concept (The "What")

A generic builder uses `Partial<T>` to accumulate properties and returns `T` from `build()`.

### Context (The "Why")

Reusable for any interface. Accumulate optional fields, validate required ones at build time.

=== "The Code"

    ```typescript
    // docs/advanced/examples/builder-generic.ts
    interface User {
      id: string;
      name: string;
      email: string;
      age?: number;
    }

    class UserBuilder {
      private data: Partial<User> = {};
      setId(id: string): this {
        this.data.id = id;
        return this;
      }
      setName(name: string): this {
        this.data.name = name;
        return this;
      }
      setEmail(email: string): this {
        this.data.email = email;
        return this;
      }
      build(): User {
        const { id, name, email } = this.data;
        if (!id || !name || !email) throw new Error('Missing required fields');
        return { id, name, email };
      }
    }

    const user = new UserBuilder()
      .setId('1')
      .setName('Alice')
      .setEmail('a@b.com')
      .build();
    console.log(user);
    ```

=== "The Explanation"

    - **`Partial<User>`** — All properties optional. **`build(): User`** — Runtime validation.
    - **`this`** — Enables chaining. Each setter returns `this`.

    Run with: `npx tsx docs/advanced/examples/builder-generic.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/builder-generic.ts
    { id: '1', name: 'Alice', email: 'a@b.com' }
    ```

---

## Summary

| Pattern | Key Idea |
|---------|----------|
| Fluent API | Return `this` for chaining |
| Type-safe steps | Different interfaces per step |
| Generic builder | `Partial<T>`; `build()` returns `T` |

Return `this` for chaining. Use different interfaces per step for type safety. Use `Partial<T>` for generic builders.
