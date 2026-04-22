# Jest

Jest is a widely used JavaScript test framework developed by Meta. It provides a batteries-included experience: test runner, assertions, mocking, and snapshots in one package. Many projects and tutorials use Jest, so understanding it is essential even if you prefer Vitest for new projects.

!!! note "Jest vs Vitest for New Projects"
    For new TypeScript/ESM projects, Vitest often offers smoother setup and native ESM support. This chapter remains valuable for existing Jest codebases and for understanding the ecosystem.

## What You Will Learn

- **Jest configuration** — setup for TypeScript and ESM projects
- **Matchers** — `expect` API and common assertions
- **Snapshots** — when and how to use snapshot testing
- **Async testing** — Promises, async/await, and `resolves`/`rejects`
- **Mocking** — `jest.fn()`, `jest.mock()`, and `jest.spyOn()`

## Prerequisites

You should understand TypeScript basics and the testing concepts from [Testing Introduction](testing-introduction.md). Familiarity with npm or pnpm is assumed.

---

## Concept: Jest in the Ecosystem

### The "What"

**Jest** is a zero-config test runner with built-in assertion library, mocking, and code coverage. It was designed for React and Node.js and has become the de facto standard for JavaScript testing.

### The "Why"

Jest requires minimal configuration for CommonJS projects. It runs tests in parallel, provides clear error messages, and includes snapshot testing. For projects already using Jest or for teams familiar with it, Jest remains a solid choice. For new TypeScript/ESM projects, Vitest often offers a smoother experience.

---

## Configuration

=== "The Code"

    ```bash
    mkdir jest-demo && cd jest-demo
    npm init -y
    npm install -D jest ts-jest @types/jest typescript
    ```

    ```javascript
    // jest.config.js
    /** @type {import('jest').Config} */
    module.exports = {
      preset: 'ts-jest',
      testEnvironment: 'node',
      roots: ['<rootDir>/src', '<rootDir>/tests'],
      testMatch: ['**/*.test.ts', '**/*.spec.ts'],
      moduleNameMapper: {
        '^@/(.*)$': '<rootDir>/src/$1',
      },
      collectCoverageFrom: ['src/**/*.ts', '!src/**/*.d.ts'],
      coverageDirectory: 'coverage',
      verbose: true,
    };
    ```

    ```json
    // package.json
    {
      "name": "jest-demo",
      "version": "1.0.0",
      "scripts": {
        "test": "jest",
        "test:watch": "jest --watch",
        "test:coverage": "jest --coverage"
      }
    }
    ```

    ```json
    // tsconfig.json
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "CommonJS",
        "strict": true,
        "esModuleInterop": true,
        "types": ["jest", "node"]
      },
      "include": ["src", "tests"]
    }
    ```

=== "The Explanation"

    - **`preset: 'ts-jest'`** — Compiles TypeScript on the fly. No separate build step.
    - **`testEnvironment: 'node'`** — Node environment. Use `'jsdom'` for DOM.
    - **`testMatch`** — Glob patterns for test files.
    - **`moduleNameMapper`** — Path aliases (e.g., `@/utils` → `src/utils`).
    - **`collectCoverageFrom`** — Which files to include in coverage.

=== "The Terminal Output"

    ```bash
    npm test
    # PASS tests/example.test.ts
    # Test Suites: 1 passed, 1 total
    # Tests:       1 passed, 1 total
    ```

---

## Matchers

Jest's `expect` API provides many matchers:

```typescript
// tests/matchers.test.ts
describe('Jest matchers', () => {
  it('toBe for primitive equality', () => {
    expect(42).toBe(42);
    expect('hello').toBe('hello');
  });

  it('toEqual for object/array equality', () => {
    expect({ a: 1 }).toEqual({ a: 1 });
    expect([1, 2]).toEqual([1, 2]);
  });

  it('toStrictEqual for strict object equality', () => {
    expect({ a: 1, b: undefined }).not.toStrictEqual({ a: 1 });
  });

  it('toContain for arrays and strings', () => {
    expect([1, 2, 3]).toContain(2);
    expect('hello').toContain('ell');
  });

  it('toHaveLength', () => {
    expect([1, 2, 3]).toHaveLength(3);
  });

  it('toThrow', () => {
    expect(() => {
      throw new Error('fail');
    }).toThrow('fail');
  });

  it('toMatchObject for partial object match', () => {
    expect({ a: 1, b: 2, c: 3 }).toMatchObject({ a: 1, b: 2 });
  });

  it('toBeGreaterThan, toBeLessThan', () => {
    expect(10).toBeGreaterThan(5);
    expect(3).toBeLessThanOrEqual(3);
  });
});
```

---

## Snapshots

### Concept (The "What")

**Snapshot testing** serializes the output of a function or component and saves it to a file. On subsequent runs, Jest compares the current output to the saved snapshot. If they differ, the test fails.

### Context (The "Why")

Snapshots are useful for UI components, serialized data, or complex object structures. They catch unintended changes quickly. Overuse leads to large snapshot files and false positives—use them for stable, meaningful output.

=== "The Code"

    ```typescript
    // src/formatter.ts
    export function formatUser(user: { id: string; name: string; email: string }): string {
      return `User: ${user.name} (${user.email}) [ID: ${user.id}]`;
    }

    export function buildReport(data: { title: string; items: string[] }): string {
      const header = `=== ${data.title} ===`;
      const body = data.items.map((item, i) => `${i + 1}. ${item}`).join('\n');
      return `${header}\n${body}`;
    }
    ```

    ```typescript
    // tests/formatter.test.ts
    import { formatUser, buildReport } from '../src/formatter';

    describe('formatUser', () => {
      it('matches snapshot', () => {
        const user = { id: 'u1', name: 'Alice', email: 'alice@example.com' };
        expect(formatUser(user)).toMatchSnapshot();
      });
    });

    describe('buildReport', () => {
      it('matches snapshot', () => {
        const data = { title: 'Inventory', items: ['Apple', 'Banana', 'Cherry'] };
        expect(buildReport(data)).toMatchSnapshot();
      });
    });
    ```

=== "The Explanation"

    - **`toMatchSnapshot()`** — First run creates the snapshot file. Later runs compare against it.
    - **Snapshot location** — By default in `__snapshots__` next to the test file.
    - **Updating snapshots** — Run `jest -u` to update when the change is intentional.
    - **Inline snapshots** — `expect(x).toMatchInlineSnapshot(\`...\`)` stores the snapshot in the test file.

=== "The Terminal Output"

    ```bash
     PASS  tests/formatter.test.ts
       formatUser
         ✓ matches snapshot
       buildReport
         ✓ matches snapshot

     Snapshot Summary
      › 2 snapshots written.

     Test Suites: 1 passed, 1 total
     Tests:       2 passed, 2 total
     ```

=== "Generated Snapshot"

    ```javascript
    // tests/__snapshots__/formatter.test.ts.snap
    exports[`formatUser matches snapshot 1`] = `"User: Alice (alice@example.com) [ID: u1]"`;

    exports[`buildReport matches snapshot 1`] = `"=== Inventory ===
    1. Apple
    2. Banana
    3. Cherry"`;
    ```

!!! danger "Snapshot Pitfalls"
    Avoid snapshotting large or frequently changing data. Prefer explicit assertions when the expected output is simple and stable.

---

## Async Testing

=== "The Code"

    ```typescript
    // src/userApi.ts
    export interface User {
      id: string;
      name: string;
    }

    export async function fetchUser(id: string): Promise<User> {
      const res = await fetch(`https://api.example.com/users/${id}`);
      if (!res.ok) throw new Error(`Failed to fetch user: ${res.status}`);
      return (await res.json()) as User;
    }

    export async function fetchUsers(ids: string[]): Promise<User[]> {
      const users = await Promise.all(ids.map(fetchUser));
      return users;
    }
    ```

    ```typescript
    // tests/userApi.test.ts
    import { fetchUser, fetchUsers } from '../src/userApi';

    // Mock fetch globally
    global.fetch = jest.fn();

    describe('fetchUser', () => {
      beforeEach(() => {
        (fetch as jest.Mock).mockReset();
      });

      it('returns user when request succeeds', async () => {
        (fetch as jest.Mock).mockResolvedValue({
          ok: true,
          json: () => Promise.resolve({ id: '1', name: 'Alice' }),
        });

        const user = await fetchUser('1');

        expect(user).toEqual({ id: '1', name: 'Alice' });
        expect(fetch).toHaveBeenCalledWith('https://api.example.com/users/1');
      });

      it('throws when request fails', async () => {
        (fetch as jest.Mock).mockResolvedValue({ ok: false, status: 404 });

        await expect(fetchUser('999')).rejects.toThrow('Failed to fetch user: 404');
      });
    });

    describe('fetchUsers', () => {
      beforeEach(() => {
        (fetch as jest.Mock).mockReset();
      });

      it('fetches multiple users in parallel', async () => {
        (fetch as jest.Mock)
          .mockResolvedValueOnce({ ok: true, json: () => Promise.resolve({ id: '1', name: 'Alice' }) })
          .mockResolvedValueOnce({ ok: true, json: () => Promise.resolve({ id: '2', name: 'Bob' }) });

        const users = await fetchUsers(['1', '2']);

        expect(users).toHaveLength(2);
        expect(users[0].name).toBe('Alice');
        expect(users[1].name).toBe('Bob');
        expect(fetch).toHaveBeenCalledTimes(2);
      });
    });
    ```

=== "The Explanation"

    - **`async`/`await`** — Jest waits for the Promise to resolve. Return the Promise or use `async` and `await`.
    - **`await expect(...).rejects.toThrow(...)`** — Asserts that an async function throws.
    - **`mockResolvedValue`** — Mocks a function that returns a resolved Promise.
    - **`mockResolvedValueOnce`** — Different return value for each call. Useful for sequential calls.
    - **`toHaveBeenCalledTimes(2)`** — Verifies the mock was called exactly twice.

=== "The Terminal Output"

    ```bash
     PASS  tests/userApi.test.ts
       fetchUser
         ✓ returns user when request succeeds
         ✓ throws when request fails
       fetchUsers
         ✓ fetches multiple users in parallel

     Test Suites: 1 passed, 1 total
     Tests:       3 passed, 3 total
     ```

---

## jest.mock() and jest.spyOn()

=== "The Code"

    ```typescript
    // src/logger.ts
    export const logger = {
      info: (msg: string) => console.log('[INFO]', msg),
      error: (msg: string) => console.error('[ERROR]', msg),
    };
    ```

    ```typescript
    // src/orderProcessor.ts
    import { logger } from './logger';

    export function processOrder(orderId: string): void {
      logger.info(`Processing order ${orderId}`);
      // Simulate order validation and persistence
      const isValid = orderId.startsWith('ord-') && orderId.length > 4;
      if (!isValid) throw new Error('Invalid order ID');
      logger.info(`Order ${orderId} completed`);
    }
    ```

    ```typescript
    // tests/orderProcessor.test.ts
    import { processOrder } from '../src/orderProcessor';
    import { logger } from '../src/logger';

    jest.mock('../src/logger', () => ({
      logger: {
        info: jest.fn(),
        error: jest.fn(),
      },
    }));

    describe('processOrder', () => {
      it('logs start and completion', () => {
        processOrder('ord-123');

        expect(logger.info).toHaveBeenCalledWith('Processing order ord-123');
        expect(logger.info).toHaveBeenCalledWith('Order ord-123 completed');
        expect(logger.info).toHaveBeenCalledTimes(2);
      });
    });
    ```

=== "The Explanation"

    - **`jest.mock('../src/logger', ...)`** — Replaces the module with a mock. Must be hoisted (at top level).
    - **`jest.spyOn(obj, 'method')`** — Wraps the real method, tracks calls, and can be restored.
    - **`mockRestore()`** — Restores the original implementation. Use in `afterEach` to avoid leakage.
    - **Business logic** — The `processOrder` function validates the order ID format and logs start/completion. The test focuses on logging behavior via mocks.

=== "The Terminal Output"

    ```bash
     PASS  tests/orderProcessor.test.ts
       processOrder
         ✓ logs start and completion

     Test Suites: 1 passed, 1 total
     Tests:       1 passed, 1 total
     ```

### Using jest.spyOn()

=== "The Code"

    ```typescript
    // tests/orderProcessor.spy.test.ts
    import { processOrder } from '../src/orderProcessor';
    import { logger } from '../src/logger';

    describe('processOrder with spy', () => {
      it('logs start and completion', () => {
        const infoSpy = jest.spyOn(logger, 'info');

        processOrder('ord-456');

        expect(infoSpy).toHaveBeenCalledWith('Processing order ord-456');
        expect(infoSpy).toHaveBeenCalledWith('Order ord-456 completed');

        infoSpy.mockRestore();
      });
    });
    ```

=== "The Explanation"

    - **`jest.spyOn(logger, 'info')`** — Wraps the real `info` method so we can assert on calls without replacing the entire module.
    - **`mockRestore()`** — Restores the original implementation after the test to avoid affecting other tests.

=== "The Terminal Output"

    ```bash
     PASS  tests/orderProcessor.spy.test.ts
       processOrder with spy
         ✓ logs start and completion

     Test Suites: 1 passed, 1 total
     Tests:       1 passed, 1 total
     ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **Config** | `ts-jest` preset, `testMatch`, `moduleNameMapper` |
| **Matchers** | `toBe`, `toEqual`, `toContain`, `toThrow`, `toMatchObject` |
| **Snapshots** | `toMatchSnapshot()`, `jest -u` to update |
| **Async** | `async`/`await`, `rejects.toThrow()`, `mockResolvedValue` |
| **Mocking** | `jest.fn()`, `jest.mock()`, `jest.spyOn()` |
| **Call verification** | `toHaveBeenCalledWith`, `toHaveBeenCalledTimes` |

Jest remains a powerful and widely adopted test framework. For new TypeScript projects, consider Vitest for better ESM and Vite integration; for existing Jest projects, the patterns in this chapter apply directly.
