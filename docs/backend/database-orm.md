# Database & ORM

Backend applications need persistent storage. This chapter covers **TypeORM** and **Prisma**, the two most popular TypeScript ORMs, plus database migrations. Both provide type-safe queries and schema management.

## Overview

An **ORM** (Object-Relational Mapper) maps database tables to TypeScript classes and rows to objects. You write queries in TypeScript instead of raw SQL. Migrations track schema changes over time. TypeORM uses decorators and entities; Prisma uses a schema file and generates a type-safe client.

## What You Will Learn

- **TypeORM** — Entities, repositories, and migrations
- **Prisma** — Schema, client, and migrations
- **Migrations** — Version-controlled schema changes
- When to choose each ORM

## Prerequisites

You should understand TypeScript classes and async/await. Basic SQL (tables, columns, relations) is helpful.

---

## TypeORM

### Concept (The "What")

**TypeORM** uses decorators to define entities (tables). Each entity maps to a table; properties map to columns. The repository pattern provides `find`, `save`, `createQueryBuilder`, and more. TypeORM supports migrations for schema evolution.

### Context (The "Why")

TypeORM is mature and flexible. It works with NestJS out of the box. Decorators keep entity definitions close to the class. You can use raw SQL when needed.

| Feature | TypeORM |
|---------|---------|
| Schema | Decorators on classes |
| Queries | Repository, QueryBuilder |
| Migrations | CLI-generated |
| NestJS | First-class support |

=== "The Code"

    ```typescript
    // src/entity/user.entity.ts
    import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm';

    @Entity('users')
    export class User {
      @PrimaryGeneratedColumn()
      id!: number;

      @Column({ length: 100 })
      name!: string;

      @Column({ unique: true })
      email!: string;

      @CreateDateColumn()
      createdAt!: Date;
    }
    ```

    ```typescript
    // src/data-source.ts
    import { DataSource } from 'typeorm';
    import { User } from './entity/user.entity.js';

    export const AppDataSource = new DataSource({
      type: 'sqlite',
      database: 'db.sqlite',
      synchronize: false,
      logging: true,
      entities: [User],
      migrations: ['dist/migrations/*.js'],
    });
    ```

    ```typescript
    // src/index.ts
    import { AppDataSource } from './data-source.js';
    import { User } from './entity/user.entity.js';

    async function main() {
      await AppDataSource.initialize();

      const userRepo = AppDataSource.getRepository(User);
      const user = userRepo.create({ name: 'Alice', email: 'alice@example.com' });
      await userRepo.save(user);

      const users = await userRepo.find();
      console.log(users);
    }
    main();
    ```

=== "The Explanation"

    - **`@Entity('users')`** — Table name.
    - **`@PrimaryGeneratedColumn()`** — Auto-increment primary key.
    - **`@Column()`** — Column; `length`, `unique` for constraints.
    - **`getRepository(User)`** — Repository for CRUD.
    - **`synchronize: false`** — Use migrations in production; avoid `synchronize: true`.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # [ User { id: 1, name: 'Alice', email: 'alice@example.com', createdAt: ... } ]
    ```

---

## TypeORM Migrations

### Concept (The "What")

**Migrations** are versioned SQL (or TypeScript) files that change the schema. You generate them from entity changes and run them in order. TypeORM tracks applied migrations in a table.

### Context (The "Why")

Schema changes must be reproducible and reversible. Migrations let you evolve the database across environments without manual SQL.

=== "The Code"

    ```bash
    npx typeorm migration:generate src/migrations/CreateUser -d src/data-source.ts
    ```

    ```typescript
    // Generated migration (simplified)
    import { MigrationInterface, QueryRunner } from 'typeorm';

    export class CreateUser1234567890 implements MigrationInterface {
      async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`
          CREATE TABLE "users" (
            "id" integer PRIMARY KEY AUTOINCREMENT,
            "name" varchar(100) NOT NULL,
            "email" varchar NOT NULL UNIQUE,
            "createdAt" datetime NOT NULL
          )
        `);
      }

      async down(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`DROP TABLE "users"`);
      }
    }
    ```

=== "The Explanation"

    - **`up`** — Apply migration.
    - **`down`** — Revert migration.
    - **`migration:run`** — Run pending migrations.
    - **`migration:revert`** — Revert last migration.

---

## Prisma

### Concept (The "What")

**Prisma** uses a schema file (`schema.prisma`) to define models. The Prisma CLI generates a type-safe client. You query with `prisma.user.findMany()`, `prisma.user.create()`, etc. Migrations are generated from schema changes.

### Context (The "Why")

Prisma offers excellent TypeScript inference. No decorators; the schema is the source of truth. The client is lightweight and works with any Node.js framework.

| Feature | Prisma |
|---------|--------|
| Schema | `schema.prisma` file |
| Queries | Generated client methods |
| Migrations | `prisma migrate` |
| Type safety | Full inference |

=== "The Code"

    ```prisma
    // prisma/schema.prisma
    generator client {
      provider = "prisma-client-js"
    }

    datasource db {
      provider = "sqlite"
      url      = "file:./dev.db"
    }

    model User {
      id        Int      @id @default(autoincrement())
      name      String
      email     String   @unique
      createdAt DateTime @default(now())
    }
    ```

    ```typescript
    // src/index.ts
    import { PrismaClient } from '@prisma/client';

    const prisma = new PrismaClient();

    async function main() {
      const user = await prisma.user.create({
        data: { name: 'Alice', email: 'alice@example.com' },
      });
      console.log(user);

      const users = await prisma.user.findMany();
      console.log(users);
    }
    main()
      .finally(() => prisma.$disconnect());
    ```

=== "The Explanation"

    - **`model User`** — Table `User`; Prisma maps to `user` table by convention.
    - **`@id @default(autoincrement())`** — Primary key.
    - **`prisma.user.create`** — Type-safe; `data` is inferred from schema.
    - **`$disconnect()`** — Close connection pool.

---

## Prisma Migrations

### Concept (The "What")

Prisma migrations are generated with `prisma migrate dev`. Each migration is a folder with `migration.sql` and metadata. `prisma migrate deploy` runs migrations in production.

### Context (The "Why")

Prisma compares schema to the database and generates SQL. Migrations are stored in `prisma/migrations/` and applied in order.

=== "The Code"

    ```bash
    npx prisma migrate dev --name add_user
    ```

    ```sql
    -- prisma/migrations/20240101120000_add_user/migration.sql
    CREATE TABLE "User" (
      "id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
      "name" TEXT NOT NULL,
      "email" TEXT NOT NULL,
      "createdAt" DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
    );
    CREATE UNIQUE INDEX "User_email_key" ON "User"("email");
    ```

=== "The Explanation"

    - **`migrate dev`** — Creates migration, applies it, regenerates client.
    - **`migrate deploy`** — Applies pending migrations (CI/production).
    - **`migrate reset`** — Drops DB, reapplies all migrations.

=== "The Terminal Output"

    ```bash
    npx prisma migrate dev --name add_user
    # Applying migration `20240101120000_add_user`
    # Generated Prisma Client
    ```

---

## Relations

### Concept (The "What")

**Relations** link entities: one-to-many, many-to-many. TypeORM uses `@OneToMany`, `@ManyToOne`, `@JoinColumn`. Prisma uses `relation` fields in the schema.

### Context (The "Why")

Real data has relationships. ORMs handle joins and eager loading so you don't write raw SQL for common patterns.

=== "The Code (Prisma)"

    ```prisma
    model Post {
      id        Int      @id @default(autoincrement())
      title     String
      authorId  Int
      author    User     @relation(fields: [authorId], references: [id])
    }

    model User {
      id    Int    @id @default(autoincrement())
      name  String
      posts Post[]
    }
    ```

    ```typescript
    const usersWithPosts = await prisma.user.findMany({
      include: { posts: true },
    });
    ```

=== "The Explanation"

    - **`@relation`** — Defines foreign key and relation.
    - **`include`** — Eager load related records.
    - **`posts Post[]`** — One user has many posts.

=== "The Terminal Output"

    ```bash
    # usersWithPosts includes nested posts for each user
    # [ { id: 1, name: 'Alice', posts: [ { id: 1, title: 'First Post', ... } ] } ]
    ```

---

## TypeORM vs Prisma

| Aspect | TypeORM | Prisma |
|--------|---------|--------|
| Schema style | Decorators | Schema file |
| NestJS | Native | Manual setup |
| Raw SQL | QueryBuilder, raw | `$queryRaw` |
| Migrations | CLI generate | `prisma migrate` |
| Learning curve | Moderate | Lower |
| Type inference | Good | Excellent |

!!! tip "Choosing an ORM"
    - **TypeORM** — NestJS projects, need for QueryBuilder, decorator-based entities.
    - **Prisma** — Maximum type safety, schema-first, any framework.

---

!!! danger "Never Use synchronize in Production"
    TypeORM's `synchronize: true` auto-updates the schema and can drop data. Always use migrations.

## Complete Runnable Example (Prisma)

=== "The Code"

    ```typescript
    // src/index.ts
    import { PrismaClient } from '@prisma/client';

    const prisma = new PrismaClient();

    async function main() {
      const user = await prisma.user.upsert({
        where: { email: 'alice@example.com' },
        create: { name: 'Alice', email: 'alice@example.com' },
        update: {},
      });

      const users = await prisma.user.findMany({
        orderBy: { createdAt: 'desc' },
      });

      console.log(users);
    }

    main()
      .catch(console.error)
      .finally(() => prisma.$disconnect());
    ```

=== "The Explanation"

    - **`upsert`** — Creates or updates; `where` finds by unique field, `create`/`update` define behavior.
    - **`orderBy`** — Sorts results; `createdAt: 'desc'` for newest first.
    - **`$disconnect()`** — Closes connection pool; call in `finally` for cleanup.

=== "The Terminal Output"

    ```bash
    npx prisma migrate dev
    npx tsx src/index.ts
    # [ { id: 1, name: 'Alice', email: 'alice@example.com', createdAt: ... } ]
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| TypeORM | Entities + decorators, `getRepository()`, migrations |
| Prisma | Schema file, generated client, `prisma migrate` |
| Migrations | Version schema changes; never use `synchronize` in production |
| Relations | Define in schema; use `include` or `relations` for eager load |
