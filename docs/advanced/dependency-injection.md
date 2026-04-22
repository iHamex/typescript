# Dependency Injection

Dependency injection (DI) provides dependencies to a component from the outside rather than creating them internally. InversifyJS and TSyringe provide container-based DI with decorators.

## What You Will Learn

- DI patterns — constructor injection and manual wiring
- InversifyJS — container, bindings, decorators
- TSyringe — lightweight DI with decorators

## Prerequisites

You should understand classes, interfaces, and decorators.

---

## DI Patterns

### Concept (The "What")

**Constructor injection** passes dependencies via the constructor. The component does not create or import its dependencies; they are provided externally.

### Context (The "Why")

Without DI, components are tightly coupled. Testing requires mocking globals. DI lets you swap implementations and inject mocks.

### The Code

```typescript
interface Logger { log(message: string): void; }
interface UserRepository { findById(id: string): Promise<{ id: string; name: string } | null>; }

class UserService {
  constructor(
    private readonly logger: Logger,
    private readonly userRepo: UserRepository
  ) {}
  async getUser(id: string) {
    this.logger.log(`Fetching user ${id}`);
    return this.userRepo.findById(id);
  }
}

class ConsoleLogger implements Logger { log(m: string): void { console.log(m); } }
class InMemoryUserRepo implements UserRepository {
  private users = new Map([['1', { id: '1', name: 'Alice' }]]);
  async findById(id: string) { return this.users.get(id) ?? null; }
}

const userService = new UserService(new ConsoleLogger(), new InMemoryUserRepo());
userService.getUser('1').then(u => console.log(u));
```

### The Analysis

- **Constructor injection** — Dependencies explicit and required. Easy to mock.
- **Manual wiring** — Create implementations and pass them. No framework needed.

---

## InversifyJS

### Concept (The "What")

InversifyJS uses a container, symbols, and decorators to register and resolve dependencies.

### The Code

```typescript
import 'reflect-metadata';
import { Container, injectable, inject } from 'inversify';

const TYPES = { Logger: Symbol('Logger'), UserRepository: Symbol('UserRepository'), UserService: Symbol('UserService') };

interface ILogger { log(message: string): void; }
interface IUserRepository { findById(id: string): Promise<{ id: string; name: string } | null>; }

@injectable()
class Logger implements ILogger { log(m: string): void { console.log(m); } }

@injectable()
class UserRepository implements IUserRepository {
  private users = new Map([['1', { id: '1', name: 'Alice' }]]);
  async findById(id: string) { return this.users.get(id) ?? null; }
}

@injectable()
class UserService {
  constructor(
    @inject(TYPES.Logger) private logger: ILogger,
    @inject(TYPES.UserRepository) private userRepo: IUserRepository
  ) {}
  async getUser(id: string) {
    this.logger.log(`Fetching user ${id}`);
    return this.userRepo.findById(id);
  }
}

const container = new Container();
container.bind<ILogger>(TYPES.Logger).to(Logger).inSingletonScope();
container.bind<IUserRepository>(TYPES.UserRepository).to(UserRepository).inSingletonScope();
container.bind<UserService>(TYPES.UserService).to(UserService);

const userService = container.get<UserService>(TYPES.UserService);
userService.getUser('1').then(u => console.log(u));
```

### The Analysis

- **`reflect-metadata`** — Required. Import first.
- **`@injectable()`** — Marks class as constructable by container.
- **`@inject(TYPES.Logger)`** — Specifies which binding to inject.
- **`container.bind(...).to(...).inSingletonScope()`** — Binds interface to implementation.

---

## TSyringe

### Concept (The "What")

TSyringe is Microsoft's lightweight DI. Simpler API than InversifyJS.

### The Code

```typescript
import 'reflect-metadata';
import { container, injectable, inject } from 'tsyringe';

const LoggerToken = Symbol('Logger');
const UserRepoToken = Symbol('UserRepository');

interface ILogger { log(message: string): void; }
interface IUserRepository { findById(id: string): Promise<{ id: string; name: string } | null>; }

@injectable()
class Logger implements ILogger { log(m: string): void { console.log(m); } }

@injectable()
class UserRepository implements IUserRepository {
  private users = new Map([['1', { id: '1', name: 'Alice' }]]);
  async findById(id: string) { return this.users.get(id) ?? null; }
}

@injectable()
class UserService {
  constructor(
    @inject(LoggerToken) private logger: ILogger,
    @inject(UserRepoToken) private userRepo: IUserRepository
  ) {}
  async getUser(id: string) {
    this.logger.log(`Fetching user ${id}`);
    return this.userRepo.findById(id);
  }
}

container.register(LoggerToken, { useClass: Logger });
container.register(UserRepoToken, { useClass: UserRepository });

const userService = container.resolve(UserService);
userService.getUser('1').then(u => console.log(u));
```

### The Analysis

- **`container.register(LoggerToken, { useClass: Logger })`** — Simpler than Inversify.
- **`container.resolve(UserService)`** — Resolves class and dependencies.

---

## Summary

| Pattern | Use Case |
|---------|----------|
| Constructor injection | Explicit dependencies; easy to test |
| InversifyJS | Large apps; complex binding |
| TSyringe | Lightweight; simple API |

Use manual DI for small projects; InversifyJS or TSyringe for larger applications.
