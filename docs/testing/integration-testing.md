# Integration Testing

Integration tests verify that multiple components work together correctly. Unlike unit tests, they use real or near-real dependencies: databases, HTTP servers, file systems, or external APIs. This chapter covers strategies for testing TypeScript applications with databases, APIs, and external services.

## What You Will Learn

- **Integration vs unit tests** — when to use each
- **Testing with databases** — SQLite in-memory, test containers, and transactions
- **Testing APIs** — in-process servers, supertest, and request/response assertions
- **Testing external services** — mocking HTTP, recording responses, and contract tests
- **Test isolation** — keeping tests independent and repeatable

## Prerequisites

You should understand unit testing with Vitest or Jest from the previous chapters. Familiarity with Express (or similar) and basic SQL is helpful.

---

## Concept: Integration Testing

### The "What"

**Integration tests** exercise two or more components together. They may use a real database, a real HTTP server, or a real file system. The goal is to catch bugs that occur at the boundaries between components—bugs that unit tests with mocks would miss.

### The "Why"

Unit tests with mocks assume your mocks match reality. Integration tests use real (or test) implementations, so they catch mismatches: wrong SQL, incorrect API contracts, or misconfigured serialization. They are slower than unit tests but provide higher confidence for critical paths.

---

## Testing with Databases

### Strategy: In-Memory SQLite

For Node.js projects using SQLite, an in-memory database gives fast, isolated tests without external setup.

!!! note "Test Isolation"
    `resetDbForTests` and a fresh `:memory:` DB per test ensure no state leaks between tests. The injectable pattern below is an alternative that avoids singletons.

=== "The Code"

    ```typescript
    // src/db.ts
    import Database from 'better-sqlite3';

    let db: Database.Database | null = null;

    export function getDb(path: string = ':memory:'): Database.Database {
      if (!db) {
        db = new Database(path);
      }
      return db;
    }

    export function initSchema(db: Database.Database): void {
      db.exec(`
        CREATE TABLE IF NOT EXISTS users (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          email TEXT UNIQUE NOT NULL,
          name TEXT
        );
      `);
    }

    // For tests: reset the singleton so each test can use a fresh DB
    export function resetDbForTests(): void {
      if (db) db.close();
      db = null;
    }
    ```

    ```typescript
    // src/userRepository.ts
import { getDb } from './db';

export interface User {
  id: number;
  email: string;
  name: string | null;
}

export function createUser(email: string, name?: string): User {
  const db = getDb();
  const stmt = db.prepare('INSERT INTO users (email, name) VALUES (?, ?)');
  const result = stmt.run(email, name ?? null);
  return { id: result.lastInsertRowid as number, email, name: name ?? null };
}

export function findUserById(id: number): User | null {
  const db = getDb();
  const row = db.prepare('SELECT * FROM users WHERE id = ?').get(id) as User | undefined;
  return row ?? null;
}

export function findUserByEmail(email: string): User | null {
  const db = getDb();
  const row = db.prepare('SELECT * FROM users WHERE email = ?').get(email) as User | undefined;
  return row ?? null;
}
```

    ```typescript
    // tests/integration/userRepository.integration.test.ts
    import { describe, it, expect, beforeEach, afterEach } from 'vitest';
    import { getDb, initSchema, resetDbForTests } from '../../src/db';
    import { createUser, findUserById, findUserByEmail } from '../../src/userRepository';

    describe('userRepository integration', () => {
      beforeEach(() => {
        resetDbForTests();
        initSchema(getDb(':memory:'));
      });

      afterEach(() => {
        resetDbForTests();
      });

      it('creates and finds user by id', () => {
        const user = createUser('alice@example.com', 'Alice');
        expect(user.id).toBeGreaterThan(0);
        expect(user.email).toBe('alice@example.com');

        const found = findUserById(user.id);
        expect(found).toEqual(user);
      });

      it('finds user by email', () => {
        createUser('bob@example.com', 'Bob');
        const found = findUserByEmail('bob@example.com');
        expect(found?.name).toBe('Bob');
      });

      it('returns null for non-existent user', () => {
        const found = findUserById(999);
        expect(found).toBeNull();
      });
    });
    ```

=== "The Explanation"

    - **`resetDbForTests()`** — Closes the singleton DB so each test gets a fresh instance.
    - **`initSchema(getDb(':memory:'))`** — Creates tables in an in-memory database. No disk I/O.
    - **`createUser` / `findUserById`** — Integration test verifies the full path from repository to SQLite.

=== "The Terminal Output"

    ```bash
     ✓ tests/integration/userRepository.integration.test.ts (3)
       ✓ userRepository integration (3)
         ✓ creates and finds user by id
         ✓ finds user by email
         ✓ returns null for non-existent user

     Test Files  1 passed (1)
          Tests  3 passed (3)
     ```

### Refactored: Injectable Database

!!! abstract "Dependency Injection"
    Passing the database as a parameter avoids singletons and makes tests easier to isolate. Each test creates its own `Database` instance.

=== "The Code"

    ```typescript
    // src/userRepository.injectable.ts
    import type Database from 'better-sqlite3';

    export interface User {
      id: number;
      email: string;
      name: string | null;
    }

    export function createUser(db: Database.Database, email: string, name?: string): User {
      const stmt = db.prepare('INSERT INTO users (email, name) VALUES (?, ?)');
      const result = stmt.run(email, name ?? null);
      return { id: result.lastInsertRowid as number, email, name: name ?? null };
    }

    export function findUserById(db: Database.Database, id: number): User | null {
      const row = db.prepare('SELECT * FROM users WHERE id = ?').get(id) as User | undefined;
      return row ?? null;
    }
    ```

    ```typescript
    // tests/integration/userRepository.injectable.test.ts
    import { describe, it, expect, beforeEach } from 'vitest';
    import Database from 'better-sqlite3';
    import { initSchema } from '../../src/db';
    import * as repo from '../../src/userRepository.injectable';

    describe('userRepository integration (injectable)', () => {
      let db: Database.Database;

      beforeEach(() => {
        db = new Database(':memory:');
        initSchema(db);
      });

      it('creates and finds user by id', () => {
        const user = repo.createUser(db, 'alice@example.com', 'Alice');
        expect(user.id).toBeGreaterThan(0);

        const found = repo.findUserById(db, user.id);
        expect(found).toEqual(user);
      });
    });
    ```

=== "The Explanation"

    - **`db` as parameter** — No singleton; each test gets a fresh in-memory DB.
    - **`initSchema(db)`** — Reuses the same schema setup from the main `db` module.

=== "The Terminal Output"

    ```bash
     ✓ tests/integration/userRepository.integration.test.ts (1)
       ✓ userRepository integration (1)
         ✓ creates and finds user by id

     Test Files  1 passed (1)
          Tests  1 passed (1)
     ```

---

## Testing APIs

### Strategy: In-Process Server with supertest

Start your HTTP server in the test and send real HTTP requests. Use `supertest` for clean request/response assertions.

=== "The Code"

    ```bash
    npm install express supertest
    npm install -D @types/supertest
    ```

    ```typescript
    // src/app.ts
    import express from 'express';

    const app = express();
    app.use(express.json());

    app.get('/health', (_, res) => {
      res.json({ status: 'ok' });
    });

    app.get('/users/:id', (req, res) => {
      const id = req.params.id;
      if (id === '1') {
        res.json({ id: 1, name: 'Alice', email: 'alice@example.com' });
      } else {
        res.status(404).json({ error: 'User not found' });
      }
    });

    app.post('/users', (req, res) => {
      const { name, email } = req.body;
      if (!name || !email) {
        return res.status(400).json({ error: 'name and email required' });
      }
      res.status(201).json({ id: 2, name, email });
    });

    export { app };
    ```

    ```typescript
    // src/server.ts
import { app } from './app';

const server = app.listen(3000, () => {
  console.log('Server on http://localhost:3000');
});

export { server };
    ```

    ```typescript
    // tests/integration/api.integration.test.ts
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import { app } from '../../src/app';

describe('API integration', () => {
  describe('GET /health', () => {
    it('returns 200 and status ok', async () => {
      const res = await request(app).get('/health');
      expect(res.status).toBe(200);
      expect(res.body).toEqual({ status: 'ok' });
    });
  });

  describe('GET /users/:id', () => {
    it('returns user when found', async () => {
      const res = await request(app).get('/users/1');
      expect(res.status).toBe(200);
      expect(res.body).toEqual({ id: 1, name: 'Alice', email: 'alice@example.com' });
    });

    it('returns 404 when not found', async () => {
      const res = await request(app).get('/users/999');
      expect(res.status).toBe(404);
      expect(res.body.error).toBe('User not found');
    });
  });

  describe('POST /users', () => {
    it('creates user and returns 201', async () => {
      const res = await request(app)
        .post('/users')
        .send({ name: 'Bob', email: 'bob@example.com' });
      expect(res.status).toBe(201);
      expect(res.body.name).toBe('Bob');
      expect(res.body.email).toBe('bob@example.com');
    });

    it('returns 400 when name missing', async () => {
      const res = await request(app).post('/users').send({ email: 'x@y.com' });
      expect(res.status).toBe(400);
      expect(res.body.error).toContain('required');
    });
  });
});
    ```

=== "The Explanation"

    - **`request(app)`** — `supertest` wraps the Express app. No need to start a real server; it handles the request lifecycle.
    - **`res.status`** — HTTP status code.
    - **`res.body`** — Parsed JSON body (Express json middleware).
    - **`.send({...})`** — Sends JSON in the request body.

=== "The Terminal Output"

    ```bash
     ✓ tests/integration/api.integration.test.ts (5)
       ✓ API integration (5)
         ✓ GET /health
         ✓ GET /users/:id (2)
         ✓ POST /users (2)

     Test Files  1 passed (1)
          Tests  5 passed (5)
     ```

---

## Testing External Services

### Strategy: Mock HTTP at the Boundary

When your code calls external APIs, mock the HTTP client so tests do not hit the network.

=== "The Code"

    ```typescript
    // src/weatherClient.ts
    export interface WeatherData {
      city: string;
      temp: number;
      condition: string;
    }

    export async function fetchWeather(apiUrl: string, city: string): Promise<WeatherData> {
      const res = await fetch(`${apiUrl}/weather?city=${encodeURIComponent(city)}`);
      if (!res.ok) throw new Error(`Weather API error: ${res.status}`);
      return (await res.json()) as WeatherData;
    }
    ```

    ```typescript
    // tests/integration/weatherClient.integration.test.ts
    import { describe, it, expect, vi, beforeEach } from 'vitest';
    import { fetchWeather } from '../../src/weatherClient';

    describe('weatherClient integration (mocked HTTP)', () => {
      const mockFetch = vi.fn();
      beforeEach(() => {
        vi.stubGlobal('fetch', mockFetch);
        vi.clearAllMocks();
      });

      it('returns weather data when API succeeds', async () => {
        mockFetch.mockResolvedValue({
          ok: true,
          json: () => Promise.resolve({ city: 'Paris', temp: 22, condition: 'Sunny' }),
        });

        const result = await fetchWeather('https://api.weather.example', 'Paris');

        expect(result).toEqual({ city: 'Paris', temp: 22, condition: 'Sunny' });
        expect(mockFetch).toHaveBeenCalledWith(
          'https://api.weather.example/weather?city=Paris'
        );
      });

      it('throws when API returns error status', async () => {
        mockFetch.mockResolvedValue({ ok: false, status: 500 });

        await expect(
          fetchWeather('https://api.weather.example', 'Unknown')
        ).rejects.toThrow('Weather API error: 500');
      });
    });
    ```

=== "The Explanation"

    - **`vi.stubGlobal('fetch', mockFetch)`** — Replaces global `fetch` so tests never hit the network.
    - **`mockResolvedValue`** — Simulates a successful HTTP response with JSON body.
    - **`vi.clearAllMocks()`** — Resets call counts between tests.

=== "The Terminal Output"

    ```bash
     ✓ tests/integration/weatherClient.integration.test.ts (2)
       ✓ weatherClient integration (mocked HTTP) (2)
         ✓ returns weather data when API succeeds
         ✓ throws when API returns error status

     Test Files  1 passed (1)
          Tests  2 passed (2)
     ```

### Strategy: Recorded Responses (VCR-style)

For more realistic tests, record real API responses once and replay them. The fixture and helper below are wired into a test.

!!! ts57 "satisfies for Fixture Type Safety"
    Using `satisfies Record<string, WeatherData>` ensures each recorded response matches the `WeatherData` interface. Typos or missing fields are caught at compile time.

=== "The Code"

    ```typescript
    // tests/fixtures/weather-api-responses.ts
    import type { WeatherData } from '../../src/weatherClient';

    export const weatherResponses = {
      'Paris': { city: 'Paris', temp: 22, condition: 'Sunny' },
      'London': { city: 'London', temp: 15, condition: 'Cloudy' },
    } satisfies Record<string, WeatherData>;

    export function mockFetchWithRecordedResponses(_baseUrl: string) {
      return async (url: string) => {
        const match = url.match(/city=([^&]+)/);
        const city = match ? decodeURIComponent(match[1]) : '';
        const data = weatherResponses[city];
        if (!data) {
          return { ok: false, status: 404 };
        }
        return {
          ok: true,
          json: () => Promise.resolve(data),
        };
      };
    }
    ```

    ```typescript
    // tests/integration/weatherClient.recorded.test.ts
    import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
    import { fetchWeather } from '../../src/weatherClient';
    import { mockFetchWithRecordedResponses } from '../fixtures/weather-api-responses';

    describe('weatherClient with recorded responses', () => {
      const baseUrl = 'https://api.weather.example';

      beforeEach(() => {
        vi.stubGlobal('fetch', mockFetchWithRecordedResponses(baseUrl));
      });

      afterEach(() => {
        vi.restoreAllMocks();
      });

      it('replays Paris from recorded fixture', async () => {
        const result = await fetchWeather(baseUrl, 'Paris');
        expect(result).toEqual({ city: 'Paris', temp: 22, condition: 'Sunny' });
      });

      it('replays London from recorded fixture', async () => {
        const result = await fetchWeather(baseUrl, 'London');
        expect(result).toEqual({ city: 'London', temp: 15, condition: 'Cloudy' });
      });

      it('returns 404 for unrecorded city', async () => {
        await expect(fetchWeather(baseUrl, 'Tokyo')).rejects.toThrow('Weather API error: 404');
      });
    });
    ```

=== "The Explanation"

    - **`mockFetchWithRecordedResponses(baseUrl)`** — Returns a fetch-like function that looks up the city in the fixture and returns the recorded response.
    - **VCR-style** — Record real API responses once, commit them, and replay in tests. No network in CI.

=== "The Terminal Output"

    ```bash
     ✓ tests/integration/weatherClient.recorded.test.ts (3)
       ✓ weatherClient with recorded responses (3)
         ✓ replays Paris from recorded fixture
         ✓ replays London from recorded fixture
         ✓ returns 404 for unrecorded city

     Test Files  1 passed (1)
          Tests  3 passed (3)
     ```

---

## Test Isolation Checklist

| Concern | Approach |
|---------|----------|
| **Database state** | New in-memory DB per test, or transactions with rollback |
| **File system** | Temp directory per test, or mock `fs` |
| **Environment variables** | Set in `beforeEach`, restore in `afterEach` |
| **Global mocks** | `beforeEach` setup, `afterEach` restore |
| **Shared server** | Start once in `beforeAll`, stop in `afterAll` if needed |

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **Integration tests** | Multiple components, real or test deps, higher confidence |
| **Database** | In-memory SQLite, injectable DB, fresh schema per test |
| **API** | `supertest` with in-process Express app |
| **External services** | Mock `fetch` or use recorded responses |
| **Isolation** | Fresh state per test; avoid shared mutable state |

Integration tests bridge the gap between unit tests and E2E tests. Use them for database access, API routes, and external service clients. Keep the suite focused on critical paths to balance speed and confidence.
