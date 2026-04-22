# Vitest

Vitest is a fast, Vite-native test runner for TypeScript and JavaScript. It uses the same config as Vite, supports ESM out of the box, and provides a Jest-compatible API. For modern TypeScript projects, Vitest is an excellent choice for unit and integration tests.

!!! abstract "Why Vitest for TypeScript 5.7+"
    Vitest uses Vite's transform pipeline, so TypeScript 5.7+ features (decorators, `satisfies`, const type parameters) work without extra configuration. Native ESM and path aliases are supported out of the box.

## What You Will Learn

- **Vitest setup** — installation and configuration in a TypeScript project
- **Writing unit tests** — `describe`, `it`, `expect`, and matchers
- **Mocking** — `vi.fn()`, `vi.mock()`, and `vi.spyOn()`
- **Coverage** — enabling and interpreting coverage reports
- **Watch mode and filtering** — running subsets of tests during development

## Prerequisites

You should understand TypeScript basics and the testing concepts from [Testing Introduction](testing-introduction.md). Familiarity with npm or pnpm is assumed.

---

## Concept: Vitest in the Ecosystem

### The "What"

**Vitest** is a test runner built on Vite. It uses Vite's transform pipeline, so TypeScript, ESM, and path aliases work without extra configuration. Its API mirrors Jest (`describe`, `it`, `expect`), making migration straightforward.

### The "Why"

Jest was designed for CommonJS and often requires extra setup for ESM and TypeScript. Vitest is built for the modern stack: native ESM, fast HMR in watch mode, and first-class TypeScript support. It is ideal for Vite-based projects and works well in any Node or browser environment.

---

## Setup

### The Code

```bash
# Create project and install Vitest
mkdir vitest-demo && cd vitest-demo
npm init -y
npm install -D vitest typescript
npx tsc --init
```

```json
// package.json
{
  "name": "vitest-demo",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['tests/**/*.test.ts', 'src/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      include: ['src/**/*.ts'],
      exclude: ['**/*.test.ts', '**/*.spec.ts'],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
});
```

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "types": ["vitest/globals"]
  },
  "include": ["src", "tests"]
}
```

### The Analysis

- **`globals: true`** — `describe`, `it`, `expect`, `vi` are available without imports.
- **`environment: 'node'`** — Tests run in Node. Use `'jsdom'` for DOM APIs.
- **`include`** — Which files are test files. Vitest discovers them automatically.
- **`coverage.provider: 'v8'`** — Uses Node's built-in coverage. Install `@vitest/coverage-v8` for coverage.
- **`types: ["vitest/globals"]`** — TypeScript recognizes global test APIs.

---

## Unit Tests

=== "The Code"

    ```typescript
    // src/stringUtils.ts
    export function capitalize(str: string): string {
      if (!str) return str;
      return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();
    }

    export function slugify(str: string): string {
      return str
        .trim()
        .toLowerCase()
        .replace(/\s+/g, '-')
        .replace(/[^a-z0-9-]/g, '');
    }
    ```

    ```typescript
    // tests/stringUtils.test.ts
    import { describe, it, expect } from 'vitest';
    import { capitalize, slugify } from '../src/stringUtils';

    describe('capitalize', () => {
      it('capitalizes the first letter and lowercases the rest', () => {
        expect(capitalize('hello')).toBe('Hello');
      });

      it('returns empty string for empty input', () => {
        expect(capitalize('')).toBe('');
      });

      it('handles single character', () => {
        expect(capitalize('a')).toBe('A');
      });
    });

    describe('slugify', () => {
      it('replaces spaces with hyphens', () => {
        expect(slugify('hello world')).toBe('hello-world');
      });

      it('removes non-alphanumeric characters', () => {
        expect(slugify('Hello, World!')).toBe('hello-world');
      });

      it('trims leading and trailing whitespace', () => {
        expect(slugify('  foo bar  ')).toBe('foo-bar');
      });
    });
    ```

=== "The Explanation"

    - **`describe('capitalize', () => {...})`** — Groups tests. Output shows the group name.
    - **`it('...', () => {...})`** — Single test. Use descriptive names.
    - **`expect(x).toBe(y)`** — Strict equality (`Object.is`). Use `toEqual` for objects/arrays.
    - **`expect(x).toBe('')`** — Edge case: empty input. Always test boundaries.

=== "The Terminal Output"

    ```bash
     ✓ tests/stringUtils.test.ts (6)
       ✓ capitalize (3)
         ✓ capitalizes the first letter and lowercases the rest
         ✓ returns empty string for empty input
         ✓ handles single character
       ✓ slugify (3)
         ✓ replaces spaces with hyphens
         ✓ removes non-alphanumeric characters
         ✓ trims leading and trailing whitespace

     Test Files  1 passed (1)
          Tests  6 passed (6)
    ```

---

## Matchers

Vitest provides a rich set of matchers (Jest-compatible):

```typescript
// tests/matchers.test.ts
import { describe, it, expect } from 'vitest';

describe('matchers', () => {
  it('toEqual for objects and arrays', () => {
    expect({ a: 1, b: 2 }).toEqual({ a: 1, b: 2 });
    expect([1, 2, 3]).toEqual([1, 2, 3]);
  });

  it('toContain for arrays and strings', () => {
    expect([1, 2, 3]).toContain(2);
    expect('hello').toContain('ell');
  });

  it('toThrow for exceptions', () => {
    expect(() => {
      throw new Error('oops');
    }).toThrow('oops');
  });

  it('toMatch for regex', () => {
    expect('user@example.com').toMatch(/^[\w.-]+@[\w.-]+\.\w+$/);
  });

  it('toBeTruthy / toBeFalsy', () => {
    expect(1).toBeTruthy();
    expect(0).toBeFalsy();
    expect(null).toBeFalsy();
  });

  it('toHaveLength', () => {
    expect([1, 2, 3]).toHaveLength(3);
    expect('abc').toHaveLength(3);
  });
});
```

---

## Mocking

### Concept (The "What")

**Mocking** replaces real dependencies with controllable doubles. You use mocks to isolate the code under test and to verify that it calls dependencies correctly.

### Context (The "Why")

A function that fetches data from an API is hard to test: it depends on the network. By mocking the fetch function, you control the response and test your logic without hitting the real API.

=== "The Code"

    ```typescript
    // src/weatherService.ts
    export interface WeatherResult {
      city: string;
      temp: number;
      condition: string;
    }

    export async function getWeather(city: string): Promise<WeatherResult> {
      const res = await fetch(`https://api.weather.example/v1/weather?city=${city}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const data = (await res.json()) as WeatherResult;
      return { city: data.city, temp: data.temp, condition: data.condition };
    }
    ```

    ```typescript
    // tests/weatherService.test.ts
    import { describe, it, expect, vi, beforeEach } from 'vitest';
    import { getWeather } from '../src/weatherService';

    describe('getWeather', () => {
      beforeEach(() => {
        vi.restoreAllMocks();
      });

      it('returns weather data for a city', async () => {
        const mockFetch = vi.fn().mockResolvedValue({
          ok: true,
          json: () => Promise.resolve({ city: 'Paris', temp: 22, condition: 'Sunny' }),
        });
        vi.stubGlobal('fetch', mockFetch);

        const result = await getWeather('Paris');

        expect(result).toEqual({ city: 'Paris', temp: 22, condition: 'Sunny' });
        expect(mockFetch).toHaveBeenCalledWith('https://api.weather.example/v1/weather?city=Paris');
      });

      it('throws when response is not ok', async () => {
        vi.stubGlobal('fetch', vi.fn().mockResolvedValue({ ok: false, status: 404 }));

        await expect(getWeather('Unknown')).rejects.toThrow('HTTP 404');
      });
    });
    ```

=== "The Explanation"

    - **`vi.fn()`** — Creates a mock function. Tracks calls and return values.
    - **`mockResolvedValue`** — For async functions. Returns a Promise that resolves to the value.
    - **`vi.stubGlobal('fetch', mockFetch)`** — Replaces global `fetch` in the test.
    - **`vi.restoreAllMocks()`** — Restores originals in `beforeEach` so tests do not affect each other.
    - **`expect(mockFetch).toHaveBeenCalledWith(...)`** — Verifies the function was called with the expected arguments.

=== "The Terminal Output"

    ```bash
     ✓ tests/weatherService.test.ts (2)
       ✓ getWeather (2)
         ✓ returns weather data for a city
         ✓ throws when response is not ok

     Test Files  1 passed (1)
          Tests  2 passed (2)
     ```

---

## vi.mock() for Module Mocking

When the dependency is imported from a module, use `vi.mock()`:

=== "The Code"

    ```typescript
    // src/orderService.ts
    import { db } from './db';

    export async function createOrder(userId: string, items: string[]): Promise<string> {
      const order = { id: crypto.randomUUID(), userId, items };
      await db.insert('orders', order);
      return order.id;
    }
    ```

    ```typescript
    // tests/orderService.test.ts
    import { describe, it, expect, vi } from 'vitest';
    import { createOrder } from '../src/orderService';

    vi.mock('../src/db', () => ({
      db: {
        insert: vi.fn().mockResolvedValue(undefined),
      },
    }));

    describe('createOrder', () => {
      it('returns a new order id', async () => {
        const id = await createOrder('user-1', ['item-a', 'item-b']);
        expect(id).toMatch(/^[0-9a-f-]{36}$/);
      });
    });
    ```

=== "The Explanation"

    - **`vi.mock('../src/db', ...)`** — Replaces the `db` module with a mock. Hoisted to top of file.
    - **`crypto.randomUUID()`** — Generates a UUID v4. The test asserts the format with a regex.

=== "The Terminal Output"

    ```bash
     ✓ tests/orderService.test.ts (1)
       ✓ createOrder (1)
         ✓ returns a new order id

     Test Files  1 passed (1)
          Tests  1 passed (1)
     ```

---

## Coverage

=== "The Code"

    ```bash
    npm install -D @vitest/coverage-v8
    ```

    ```bash
    npm run test:coverage
    ```

=== "The Explanation"

    - **% Stmts** — Statements executed.
    - **% Branch** — Branches (if/else, ternary) exercised.
    - **% Funcs** — Functions called.
    - **% Lines** — Lines executed.

=== "The Terminal Output"

    ```
     % Coverage report from v8
     ------------------|---------|----------|---------|---------|
     File              | % Stmts | % Branch | % Funcs | % Lines |
     ------------------|---------|----------|---------|---------|
     All files         |   85.71 |    75    |     100 |   85.71 |
      stringUtils.ts   |     100 |      100 |     100 |     100 |
      weatherService.ts|   71.42 |    50    |     100 |   71.42 |
     ------------------|---------|----------|---------|---------|
     ```

!!! note "Coverage as a Guide"
    High coverage does not guarantee correctness. Use coverage to find untested code, not as a goal. Aim for meaningful tests over 100% coverage.

---

## Watch Mode and Filtering

```bash
# Run all tests in watch mode (default with `vitest`)
npm test

# Run once (CI mode)
npm run test:run

# Run only tests matching a pattern
npx vitest run -t "capitalize"

# Run tests in a specific file
npx vitest run tests/stringUtils.test.ts
```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **Setup** | `vitest.config.ts`, `globals: true`, `environment: 'node'` |
| **Unit tests** | `describe`, `it`, `expect` with matchers |
| **Matchers** | `toBe`, `toEqual`, `toContain`, `toThrow`, `toMatch` |
| **Mocking** | `vi.fn()`, `vi.mock()`, `vi.stubGlobal()`, `vi.spyOn()` |
| **Coverage** | `@vitest/coverage-v8`, `vitest run --coverage` |
| **Watch** | `vitest` for watch mode; `vitest run` for CI |

Vitest is fast, TypeScript-friendly, and Jest-compatible. Use it as your primary unit and integration test runner for modern TypeScript projects.
