# NestJS Advanced

This chapter covers advanced NestJS patterns: guards, interceptors, pipes, and custom decorators. These are the building blocks for cross-cutting concerns like authentication, validation, and response transformation.

## Overview

NestJS provides **guards** (authorization), **interceptors** (request/response transformation), **pipes** (validation and transformation), and **decorators** (metadata and parameter extraction). Together they keep controllers clean while handling auth, validation, logging, and error formatting.

## What You Will Learn

- **Guards** — Route protection and role-based access
- **Interceptors** — Response wrapping, logging, and timeouts
- **Pipes** — Validation and transformation
- **Custom decorators** — Parameter and metadata extraction
- Combining these in a complete API

## Prerequisites

You should understand [NestJS Introduction](nestjs-introduction.md): modules, controllers, and providers. Familiarity with decorators and middleware concepts helps.

---

## Guards

### Concept (The "What")

A **guard** is a class that implements `CanActivate`. It returns `true` or `false` (or throws). If `false`, the request is denied (403 by default). Guards run before the route handler.

### Context (The "Why")

Authorization checks (e.g. "is user logged in?", "does user have role X?") belong in guards. They centralize logic and can be applied per-route or per-controller.

| Guard Use | Purpose |
|-----------|---------|
| Auth | Require valid JWT |
| Roles | Check user role |
| Ownership | Check resource belongs to user |

=== "The Code"

    ```typescript
    // src/guards/auth.guard.ts
    import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from '@nestjs/common';
    import { Request } from 'express';

    @Injectable()
    export class AuthGuard implements CanActivate {
      canActivate(context: ExecutionContext): boolean {
        const req = context.switchToHttp().getRequest<Request>();
        const token = req.headers['authorization']?.replace('Bearer ', '');
        if (!token) {
          throw new UnauthorizedException('Missing token');
        }
        // In production: verify JWT and attach user to req
        (req as Request & { user: { id: number } }).user = { id: 1 };
        return true;
      }
    }
    ```

    ```typescript
    // Usage
    @UseGuards(AuthGuard)
    @Get('profile')
    getProfile(@Req() req: Request) {
      return { user: (req as Request & { user: unknown }).user };
    }
    ```

=== "The Explanation"

    - **`CanActivate`** — Interface with `canActivate(context)`.
    - **`ExecutionContext`** — Access to request, handler, and class.
    - **`switchToHttp().getRequest()`** — Get Express request.
    - **`@UseGuards(AuthGuard)`** — Apply guard to route or controller.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/items/profile
    # {"statusCode":401,"message":"Missing token"}

    curl -H "Authorization: Bearer <token>" http://localhost:3000/items/profile
    # {"user":{"id":1}}
    ```

---

## Interceptors

### Concept (The "What")

An **interceptor** implements `NestInterceptor`. It wraps the handler with `next.handle().pipe(...)`. You can transform the request before the handler, the response after, or add logging.

### Context (The "Why")

Interceptors handle cross-cutting concerns: wrapping responses in `{ data, meta }`, logging, and timeouts. They run around the handler, similar to middleware but with access to the response stream.

=== "The Code"

    ```typescript
    // src/interceptors/transform.interceptor.ts
    import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
    import { Observable } from 'rxjs';
    import { map } from 'rxjs/operators';

    @Injectable()
    export class TransformInterceptor<T> implements NestInterceptor<T, { data: T }> {
      intercept(context: ExecutionContext, next: CallHandler): Observable<{ data: T }> {
        return next.handle().pipe(
          map((data) => ({ data }))
        );
      }
    }
    ```

    ```typescript
    // src/interceptors/logging.interceptor.ts
    import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common';
    import { Observable } from 'rxjs';
    import { tap } from 'rxjs/operators';

    @Injectable()
    export class LoggingInterceptor implements NestInterceptor {
      intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
        const req = context.switchToHttp().getRequest();
        const now = Date.now();
        return next.handle().pipe(
          tap(() => console.log(`${req.method} ${req.url} ${Date.now() - now}ms`))
        );
      }
    }
    ```

=== "The Explanation"

    - **`next.handle()`** — Returns Observable of handler result.
    - **`map()`** — Transforms response; wraps in `{ data }`.
    - **`tap()`** — Side effect (logging) without changing value.
    - **Global registration** — `app.useGlobalInterceptors(new TransformInterceptor())` in `main.ts`.

=== "The Terminal Output"

    ```bash
    # With TransformInterceptor: responses wrapped in { data: ... }
    curl http://localhost:3000/items
    # {"data":[{"id":1,"name":"Item 1"},...]}

    # LoggingInterceptor logs: GET /items 12ms
    ```

---

## Pipes

### Concept (The "What")

A **pipe** implements `PipeTransform`. It receives input and returns transformed output (or throws). Pipes run before the route handler. They validate and transform query params, body, and route params.

### Context (The "Why")

Validation is repetitive. Pipes centralize it. NestJS provides `ValidationPipe` (with `class-validator`) and `ParseIntPipe`. Custom pipes handle domain-specific transforms.

=== "The Code"

    ```typescript
    // src/pipes/parse-int.pipe.ts (custom, for learning)
    import { PipeTransform, Injectable, BadRequestException } from '@nestjs/common';

    @Injectable()
    export class ParseIntPipe implements PipeTransform<string, number> {
      transform(value: string): number {
        const val = parseInt(value, 10);
        if (isNaN(val)) {
          throw new BadRequestException('Validation failed');
        }
        return val;
      }
    }
    ```

    ```typescript
    // Usage with class-validator DTO
    import { IsString, IsEmail, MinLength } from 'class-validator';

    export class CreateUserDto {
      @IsString()
      @MinLength(1)
      name!: string;

      @IsEmail()
      email!: string;
    }

    @Post()
    create(@Body(ValidationPipe) dto: CreateUserDto) {
      return this.usersService.create(dto);
    }
    ```

=== "The Explanation"

    - **`PipeTransform<T, R>`** — `transform(value: T): R`.
    - **`ValidationPipe`** — Uses `class-validator` on DTO class.
    - **`@Body(ValidationPipe)`** — Validates body before handler; throws on invalid.

---

## Custom Decorators

### Concept (The "What")

**Custom decorators** are functions that return parameter or method decorators. They extract data (e.g. user from request) or attach metadata for guards. Common pattern: `createParamDecorator`.

### Context (The "Why")

`@Req()` gives the whole request. A custom `@User()` decorator returns `req.user` directly. It keeps controllers clean and is reusable.

=== "The Code"

    ```typescript
    // src/decorators/user.decorator.ts
    import { createParamDecorator, ExecutionContext } from '@nestjs/common';

    export const User = createParamDecorator(
      (data: string | undefined, ctx: ExecutionContext) => {
        const req = ctx.switchToHttp().getRequest();
        const user = req.user;
        return data ? user?.[data] : user;
      }
    );
    ```

    ```typescript
    // Usage
    @Get('profile')
    getProfile(@User() user: UserEntity) {
      return user;
    }

    @Get('profile')
    getProfile(@User('id') userId: number) {
      return { userId };
    }
    ```

=== "The Explanation"

    - **`createParamDecorator`** — Factory for parameter decorators.
    - **`data`** — Optional argument passed to decorator (e.g. `@User('id')`).
    - **`ctx`** — Execution context for request access.
    - **Return value** — Injected as parameter value.

---

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/main.ts
    import { NestFactory } from '@nestjs/core';
    import { AppModule } from './app.module.js';
    import { ValidationPipe } from '@nestjs/common';

    async function bootstrap() {
      const app = await NestFactory.create(AppModule);
      app.useGlobalPipes(new ValidationPipe({ whitelist: true }));
      await app.listen(3000);
    }
    bootstrap();
    ```

    ```typescript
    // src/app.module.ts
    import { Module } from '@nestjs/common';
    import { ItemsModule } from './items/items.module.js';

    @Module({
      imports: [ItemsModule],
    })
    export class AppModule {}
    ```

    ```typescript
    // src/items/items.module.ts
    import { Module } from '@nestjs/common';
    import { ItemsController } from './items.controller.js';
    import { ItemsService } from './items.service.js';

    @Module({
      controllers: [ItemsController],
      providers: [ItemsService],
    })
    export class ItemsModule {}
    ```

    ```typescript
    // src/items/dto/create-item.dto.ts
    import { IsString, MinLength } from 'class-validator';

    export class CreateItemDto {
      @IsString()
      @MinLength(1)
      name!: string;
    }
    ```

    ```typescript
    // src/items/items.controller.ts
    import { Controller, Get, Post, Body, Param, ParseIntPipe, UseGuards } from '@nestjs/common';
    import { ItemsService } from './items.service.js';
    import { CreateItemDto } from './dto/create-item.dto.js';
    import { AuthGuard } from '../guards/auth.guard.js';

    @Controller('items')
    export class ItemsController {
      constructor(private readonly itemsService: ItemsService) {}

      @Get()
      findAll() {
        return this.itemsService.findAll();
      }

      @UseGuards(AuthGuard)
      @Post()
      create(@Body() dto: CreateItemDto) {
        return this.itemsService.create(dto);
      }
    }
    ```

=== "The Explanation"

    - **`useGlobalPipes(ValidationPipe)`** — Validates all DTOs.
    - **`whitelist: true`** — Strips extra properties.
    - **`@UseGuards(AuthGuard)`** — Protects POST route.
    - **`CreateItemDto`** — Validated by `class-validator` via `ValidationPipe`.

=== "The Terminal Output"

    ```bash
    npm run start:dev

    curl http://localhost:3000/items
    # [{"id":1,"name":"Item 1"},{"id":2,"name":"Item 2"}]

    curl -X POST http://localhost:3000/items -H "Authorization: Bearer <token>" -H "Content-Type: application/json" -d '{"name":"Item 3"}'
    # {"id":3,"name":"Item 3"}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Guard | `CanActivate`, `@UseGuards()`, `ExecutionContext` |
| Interceptor | `NestInterceptor`, `next.handle().pipe()` |
| Pipe | `PipeTransform`, `ValidationPipe`, `ParseIntPipe` |
| Decorator | `createParamDecorator` for `@User()` etc. |

!!! tip "Best Practices"
    - Use guards for auth and authorization only.
    - Use interceptors for response transformation and logging.
    - Use pipes for validation and transformation.
    - Custom decorators keep controllers clean.
