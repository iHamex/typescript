# GraphQL

GraphQL is a query language and runtime for APIs. Clients request exactly the fields they need; one endpoint serves all operations. This chapter covers schema design, resolvers, and **type-graphql** for type-safe GraphQL with TypeScript.

## Overview

Unlike REST, GraphQL uses a **single endpoint** and a **schema** that defines types and operations. Clients send queries (read) or mutations (write). Resolvers fetch data for each field. **type-graphql** uses decorators to build the schema from TypeScript classes, keeping types in sync.

## What You Will Learn

- **GraphQL schema** — Types, queries, mutations
- **Resolvers** — Field resolution and data fetching
- **type-graphql** — Decorator-based schema with TypeScript
- **Apollo Server** — Running a GraphQL server
- A complete runnable example

## Prerequisites

You should understand TypeScript classes and decorators. Basic HTTP and async/await are required. REST experience helps contrast with GraphQL.

---

## GraphQL Concepts

### Concept (The "What")

GraphQL has **types** (object shapes), **queries** (read operations), and **mutations** (write operations). The schema is the contract. Clients send documents that specify fields; the server returns only those fields.

### Context (The "Why")

REST often over-fetches or under-fetches. GraphQL lets clients request exactly what they need in one round-trip. The schema is self-documenting and enables tooling (e.g. GraphQL Playground).

| Concept | Purpose |
|---------|---------|
| **Type** | Object shape (User, Post) |
| **Query** | Read operation |
| **Mutation** | Write operation |
| **Resolver** | Function that fetches data for a field |

=== "Schema Example"

    ```graphql
    type User {
      id: ID!
      name: String!
      email: String!
    }

    type Query {
      user(id: ID!): User
      users: [User!]!
    }

    type Mutation {
      createUser(name: String!, email: String!): User!
    }
    ```

=== "Client Query"

    ```graphql
    query {
      user(id: "1") {
        name
        email
      }
    }
    ```

---

## type-graphql

### Concept (The "What")

**type-graphql** builds a GraphQL schema from TypeScript classes using decorators. You define object types, resolvers, and input types. The schema stays in sync with TypeScript types.

### Context (The "Why")

Manual schema + resolvers leads to drift. type-graphql generates the schema from decorators, so TypeScript is the source of truth. You get type-safe resolvers and validation.

| Decorator | Purpose |
|-----------|---------|
| `@ObjectType()` | GraphQL object type |
| `@Field()` | Field on type |
| `@Query()` | Query resolver |
| `@Mutation()` | Mutation resolver |
| `@InputType()` | Input for mutations |
| `@Arg()` | Argument for resolver |

=== "The Code"

    ```typescript
    // src/schema/user.type.ts
    import { ObjectType, Field, ID } from 'type-graphql';

    @ObjectType()
    export class User {
      @Field(() => ID)
      id!: number;

      @Field()
      name!: string;

      @Field()
      email!: string;
    }
    ```

    ```typescript
    // src/schema/user.resolver.ts
    import { Query, Mutation, Arg, Resolver } from 'type-graphql';
    import { User } from './user.type.js';

    const users: User[] = [
      { id: 1, name: 'Alice', email: 'alice@example.com' },
    ];

    @Resolver(User)
    export class UserResolver {
      @Query(() => [User])
      users(): User[] {
        return users;
      }

      @Query(() => User, { nullable: true })
      user(@Arg('id') id: number): User | undefined {
        return users.find((u) => u.id === id);
      }

      @Mutation(() => User)
      createUser(
        @Arg('name') name: string,
        @Arg('email') email: string
      ): User {
        const user: User = {
          id: users.length + 1,
          name,
          email,
        };
        users.push(user);
        return user;
      }
    }
    ```

=== "The Explanation"

    - **`@ObjectType()`** — Registers as GraphQL type.
    - **`@Field(() => ID)`** — ID scalar; arrow for circular refs.
    - **`@Resolver(User)`** — Resolver for User type.
    - **`@Query(() => [User])`** — Query returning array of User.
    - **`@Arg('id')`** — Argument; type inferred from param.

---

## Apollo Server Setup

### Concept (The "What")

**Apollo Server** is a GraphQL server for Node.js. You pass a schema and (optionally) resolvers. It handles parsing, validation, and execution. type-graphql builds the schema; Apollo runs it.

### Context (The "Why")

Apollo is the standard GraphQL server. It integrates with Express, supports subscriptions, and provides playground for testing.

=== "The Code"

    ```typescript
    // src/index.ts
    import { ApolloServer } from '@apollo/server';
    import { expressMiddleware } from '@apollo/server/express4';
    import express from 'express';
    import { buildSchema } from 'type-graphql';
    import { UserResolver } from './schema/user.resolver.js';

    async function main() {
      const schema = await buildSchema({
        resolvers: [UserResolver],
      });

      const app = express();
      const server = new ApolloServer({ schema });

      await server.start();
      app.use(
        '/graphql',
        express.json(),
        expressMiddleware(server)
      );

      app.listen(4000, () => {
        console.log('GraphQL at http://localhost:4000/graphql');
      });
    }
    main();
    ```

=== "The Explanation"

    - **`buildSchema`** — Builds schema from resolvers.
    - **`expressMiddleware(server)`** — Mounts GraphQL at `/graphql`.
    - **Playground** — Apollo serves GraphQL Playground at the same URL (in dev).

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # GraphQL at http://localhost:4000/graphql
    # Open in browser for Playground; POST queries to /graphql
    ```

---

## Input Types and Validation

### Concept (The "What")

**Input types** define mutation arguments. type-graphql supports `class-validator` for validation. Invalid input returns validation errors in the response.

### Context (The "Why")

Mutations need structured input. Input types keep arguments organized. Validation ensures data integrity before business logic runs.

=== "The Code"

    ```typescript
    // src/schema/create-user.input.ts
    import { InputType, Field } from 'type-graphql';
    import { IsEmail, MinLength } from 'class-validator';

    @InputType()
    export class CreateUserInput {
      @Field()
      @MinLength(1)
      name!: string;

      @Field()
      @IsEmail()
      email!: string;
    }
    ```

    ```typescript
    // In resolver
    @Mutation(() => User)
    async createUser(@Arg('input') input: CreateUserInput): Promise<User> {
      const user: User = {
        id: users.length + 1,
        ...input,
      };
      users.push(user);
      return user;
    }
    ```

=== "The Explanation"

    - **`@InputType()`** — GraphQL input type (not object type).
    - **`@IsEmail()`, `@MinLength(1)`** — class-validator; use `validateOrReject` or Apollo validation plugin.
    - **`@Arg('input')`** — Single input object for complex mutations.

=== "The Terminal Output"

    ```bash
    # Invalid input returns validation errors in GraphQL response
    # {"errors":[{"message":"name must be longer than or equal to 1 characters"}]}
    ```

---

!!! ts57 "Decorators in type-graphql"
    type-graphql uses Stage 3 decorators for schema definition. TypeScript 5.7+ supports these natively.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/index.ts
    import { ApolloServer } from '@apollo/server';
    import { expressMiddleware } from '@apollo/server/express4';
    import express from 'express';
    import { buildSchema } from 'type-graphql';
    import { UserResolver } from './schema/user.resolver.js';

    async function main() {
      const schema = await buildSchema({
        resolvers: [UserResolver],
      });

      const server = new ApolloServer({ schema });
      await server.start();

      const app = express();
      app.use(express.json());
      app.use('/graphql', expressMiddleware(server));

      app.listen(4000, () => {
        console.log('GraphQL at http://localhost:4000/graphql');
      });
    }
    main();
    ```

    ```typescript
    // src/schema/user.type.ts
    import { ObjectType, Field, ID } from 'type-graphql';

    @ObjectType()
    export class User {
      @Field(() => ID)
      id!: number;

      @Field()
      name!: string;

      @Field()
      email!: string;
    }
    ```

    ```typescript
    // src/schema/user.resolver.ts
    import { Query, Mutation, Arg, Resolver } from 'type-graphql';
    import { User } from './user.type.js';

    const users: User[] = [];

    @Resolver()
    export class UserResolver {
      @Query(() => [User])
      users(): User[] {
        return users;
      }

      @Mutation(() => User)
      createUser(
        @Arg('name') name: string,
        @Arg('email') email: string
      ): User {
        const user: User = { id: users.length + 1, name, email };
        users.push(user);
        return user;
      }
    }
    ```

=== "The Explanation"

    - **`buildSchema`** — Builds GraphQL schema from resolver classes.
    - **`UserResolver`** — `@Query` and `@Mutation` map to GraphQL operations.
    - **`users` array** — In-memory store; replace with database in production.
    - **`expressMiddleware(server)`** — Mounts Apollo at `/graphql`; Playground available in dev.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # GraphQL at http://localhost:4000/graphql

    # POST /graphql
    # Body: { "query": "mutation { createUser(name: \"Alice\", email: \"a@b.com\") { id name } }" }
    # Response: { "data": { "createUser": { "id": "1", "name": "Alice" } } }
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Schema | Types, Query, Mutation; decorators with type-graphql |
| Resolvers | `@Query`, `@Mutation`, `@Arg`, `@Field` |
| type-graphql | Schema from TypeScript; type-safe |
| Apollo | `ApolloServer`, `expressMiddleware` |

!!! tip "Best Practices"
    - Use input types for complex mutation args.
    - Avoid N+1: use DataLoader for batched resolvers.
    - Validate inputs with class-validator.
    - Document schema with descriptions (`@Field({ description: '...' })`).
