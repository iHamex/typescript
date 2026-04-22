# NestJS Introduction

NestJS is an opinionated Node.js framework built for scalable server-side applications. It uses TypeScript by default and combines concepts from Angular (decorators, dependency injection) with Express or Fastify under the hood.

## Overview

NestJS organizes code into **modules**, **controllers**, and **providers**. Controllers handle HTTP requests; providers are injectable services. The framework's dependency injection (DI) container wires everything together. You get structure, testability, and a clear path from route to business logic.

## What You Will Learn

- **Architecture** — Modules, controllers, providers
- **Controllers** — Route handlers with decorators
- **Providers** — Injectable services and DI
- **Bootstrapping** — Main entry and module composition
- A complete runnable NestJS app

## Prerequisites

You should understand Express basics (routing, middleware) and TypeScript decorators. Familiarity with dependency injection helps.

---

## NestJS Architecture

### Concept (The "What")

NestJS uses a **modular** architecture. Each feature lives in a module that declares controllers and providers. The root module imports feature modules. The DI container creates instances and injects dependencies.

### Context (The "Why")

Large apps need structure. Modules group related code; DI makes testing easy (mock providers) and avoids global state. NestJS enforces this structure from the start.

| Building Block | Purpose |
|----------------|---------|
| **Module** | Groups controllers and providers; imports other modules |
| **Controller** | Handles HTTP requests; maps routes to methods |
| **Provider** | Injectable service; business logic, DB access |
| **Guard** | Authorization (runs before route handler) |
| **Interceptor** | Transform request/response (runs around handler) |

---

## Creating a NestJS Project

### Concept (The "What")

Use the Nest CLI to scaffold a project. It generates `main.ts`, `app.module.ts`, and a basic controller. You extend with your own modules and services.

### Context (The "Why")

The CLI sets up TypeScript, module structure, and scripts. You focus on business logic instead of configuration.

=== "The Code"

    ```bash
    npx @nestjs/cli new my-app
    cd my-app
    npm run start:dev
    ```

=== "The Explanation"

    - **`nest new`** — Creates project with `src/`, `main.ts`, `app.module.ts`.
    - **`start:dev`** — Runs with hot reload.

---

## Modules

### Concept (The "What")

A **module** is a class decorated with `@Module()`. It declares `controllers`, `providers`, and `imports` (other modules). Exported providers can be used by importing modules.

### Context (The "Why")

Modules encapsulate features. `UsersModule` owns user-related controllers and services. Other modules import it to use `UsersService`. This keeps dependencies explicit.

=== "The Code"

    ```typescript
    // src/users/users.module.ts
    import { Module } from '@nestjs/common';
    import { UsersController } from './users.controller.js';
    import { UsersService } from './users.service.js';

    @Module({
      controllers: [UsersController],
      providers: [UsersService],
      exports: [UsersService],
    })
    export class UsersModule {}
    ```

=== "The Explanation"

    - **`controllers`** — HTTP handlers for this module.
    - **`providers`** — Injectable services.
    - **`exports`** — `UsersService` can be injected in other modules that import `UsersModule`.

---

## Controllers

### Concept (The "What")

A **controller** is a class decorated with `@Controller()`. Method decorators (`@Get()`, `@Post()`, etc.) map HTTP methods and paths to handler methods. Route parameters and body are available via decorators.

### Context (The "Why")

Controllers are thin: they validate input, call services, and return responses. Decorators keep routing declarative and type-safe.

=== "The Code"

    ```typescript
    // src/users/users.controller.ts
    import { Controller, Get, Post, Body, Param, ParseIntPipe } from '@nestjs/common';
    import { UsersService } from './users.service.js';

    @Controller('users')
    export class UsersController {
      constructor(private readonly usersService: UsersService) {}

      @Get()
      findAll() {
        return this.usersService.findAll();
      }

      @Get(':id')
      findOne(@Param('id', ParseIntPipe) id: number) {
        return this.usersService.findOne(id);
      }

      @Post()
      create(@Body() body: { name: string; email: string }) {
        return this.usersService.create(body);
      }
    }
    ```

=== "The Explanation"

    - **`@Controller('users')`** — Base path `/users`.
    - **`@Get()`, `@Post()`** — HTTP method decorators.
    - **`@Param('id', ParseIntPipe)`** — Route param, parsed to number.
    - **`@Body()`** — Request body; type hint for validation (use DTOs in production).
    - **Constructor injection** — `UsersService` is injected by the DI container.

---

## Providers

### Concept (The "What")

A **provider** is a class (or value) that can be injected. It is registered in a module's `providers` array. NestJS creates a singleton by default and injects it where requested.

### Context (The "Why")

Services hold business logic. Controllers stay thin. Testing is easy: provide a mock `UsersService` in tests.

=== "The Code"

    ```typescript
    // src/users/users.service.ts
    import { Injectable } from '@nestjs/common';

    interface User {
      id: number;
      name: string;
      email: string;
    }

    @Injectable()
    export class UsersService {
      private users: User[] = [
        { id: 1, name: 'Alice', email: 'alice@example.com' },
        { id: 2, name: 'Bob', email: 'bob@example.com' },
      ];

      findAll(): User[] {
        return this.users;
      }

      findOne(id: number): User | undefined {
        return this.users.find((u) => u.id === id);
      }

      create(dto: { name: string; email: string }): User {
        const user: User = {
          id: this.users.length + 1,
          ...dto,
        };
        this.users.push(user);
        return user;
      }
    }
    ```

=== "The Explanation"

    - **`@Injectable()`** — Marks the class as injectable.
    - **Constructor injection** — `UsersController` receives `UsersService` automatically.
    - **Singleton** — One instance per module by default.

---

!!! abstract "NestJS Module Architecture"
    Modules group controllers and providers. The DI container injects dependencies automatically—no manual wiring.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/main.ts
    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module.js';

    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      await app.listen(3000);
    }
    bootstrap();
    ```

    ```typescript
    // src/app.module.ts
    import { Module } from '@nestjs/common';
    import { UsersModule } from './users/users.module.js';

    @Module({
      imports: [UsersModule],
    })
    export class AppModule {}
    ```

    ```typescript
    // src/users/users.module.ts
    import { Module } from '@nestjs/common';
    import { UsersController } from './users.controller.js';
    import { UsersService } from './users.service.js';

    @Module({
      controllers: [UsersController],
      providers: [UsersService],
    })
    export class UsersModule {}
    ```

    ```typescript
    // src/users/users.controller.ts
    import { Controller, Get, Post, Body, Param, ParseIntPipe, NotFoundException } from '@nestjs/common';
    import { UsersService } from './users.service.js';

    @Controller('users')
    export class UsersController {
      constructor(private readonly usersService: UsersService) {}

      @Get()
      findAll() {
        return this.usersService.findAll();
      }

      @Get(':id')
      findOne(@Param('id', ParseIntPipe) id: number) {
        const user = this.usersService.findOne(id);
        if (!user) throw new NotFoundException('User not found');
        return user;
      }

      @Post()
      create(@Body() body: { name: string; email: string }) {
        return this.usersService.create(body);
      }
    }
    ```

    ```typescript
    // src/users/users.service.ts
    import { Injectable } from '@nestjs/common';

    @Injectable()
    export class UsersService {
      private users: { id: number; name: string; email: string }[] = [
        { id: 1, name: 'Alice', email: 'alice@example.com' },
      ];

      findAll() {
        return this.users;
      }

      findOne(id: number) {
        return this.users.find((u) => u.id === id);
      }

      create(dto: { name: string; email: string }) {
        const user = { id: this.users.length + 1, ...dto };
        this.users.push(user);
        return user;
      }
    }
    ```

=== "The Explanation"

    - **`NestFactory.create(AppModule)`** — Bootstraps the app from the root module.
    - **`UsersModule`** — Imports controller and service; DI wires `UsersService` into `UsersController`.
    - **`findOne`** — Throws `NotFoundException` for 404; NestJS formats the response.
    - **`@Body()`** — Request body; use DTOs with `class-validator` for validation in production.

=== "The Terminal Output"

    ```bash
    npm run start:dev

    curl http://localhost:3000/users
    # [{"id":1,"name":"Alice","email":"alice@example.com"}]

    curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"name":"Bob","email":"bob@example.com"}'
    # {"id":2,"name":"Bob","email":"bob@example.com"}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Module | `@Module({ controllers, providers, imports, exports })` |
| Controller | `@Controller()`, `@Get()`, `@Post()`, `@Param()`, `@Body()` |
| Provider | `@Injectable()`, constructor injection |
| Bootstrap | `NestFactory.create(AppModule)`, `app.listen()` |

!!! tip "Best Practices"
    - Keep controllers thin; put logic in services.
    - Use DTOs with `class-validator` for request validation.
    - Export only what other modules need.
    - Use `ParseIntPipe` and similar for route params.
