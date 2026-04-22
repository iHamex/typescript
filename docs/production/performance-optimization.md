# Performance Optimization

Performance optimization improves load times, reduces resource usage, and enhances user experience. This chapter covers profiling, caching, lazy loading, code splitting, and database optimization with complete runnable examples.

## Overview

**Performance optimization** targets bottlenecks: slow functions, large bundles, redundant computations, and inefficient data access. **Profiling** identifies hot paths. **Caching** avoids repeated work. **Lazy loading** and **code splitting** defer non-critical code. Apply these techniques systematically after measuring.

## What You Will Learn

- **Profiling** — CPU and memory profiling with Node.js and Chrome DevTools
- **Caching** — In-memory, Redis, and HTTP caching strategies
- **Lazy loading** — Dynamic imports and route-based code splitting
- **Code splitting** — Vendor chunks, manual chunks, and bundle analysis

## Prerequisites

You should understand TypeScript, Node.js, and basic HTTP. Familiarity with React or similar frameworks helps for frontend examples. Vite or Webpack knowledge is useful.

---

!!! note "Measure Before Optimizing"
    Profile first to find real bottlenecks. Optimizing without data often wastes effort.

## Profiling

### Concept (The "What")

**Profiling** measures where your program spends time (CPU) and memory. **CPU profiling** identifies hot functions. **Memory profiling** finds allocations and leaks. Node.js provides `--prof`, `--inspect`, and the `v8` module for programmatic snapshots.

### Context (The "Why")

Optimizing without data is guesswork. A function that "feels" slow might be fine; the real bottleneck could be elsewhere. Profiling reveals the truth.

=== "The Code"

    ```bash
    # CPU profiling: generate V8 log
    node --prof src/index.js

    # Interactive profiling with DevTools
    node --inspect src/index.js
    # Open chrome://inspect, click "inspect", use Profiler tab

    # Heap snapshot for memory analysis
    node --inspect src/index.js
    # In DevTools: Memory tab -> Take heap snapshot
    ```

    ```typescript
    // src/profiling.ts
    import v8 from 'v8';
    import fs from 'fs';

    // Programmatic heap snapshot
    const snapshotPath = v8.writeHeapSnapshot();
    console.log('Heap snapshot written:', snapshotPath);

    // Heap statistics
    const stats = v8.getHeapStatistics();
    console.log('Used heap:', stats.used_heap_size);
    console.log('Total heap:', stats.total_heap_size);
    ```

=== "The Explanation"

    - **`--prof`** — Generates `isolate-*-v8.log`. Process with `node --prof-process` or Chrome DevTools.
    - **`--inspect`** — Enables DevTools protocol. Connect via `chrome://inspect`.
    - **`v8.writeHeapSnapshot()`** — Writes heap snapshot to file. Open in DevTools Memory tab.
    - **`v8.getHeapStatistics()`** — Returns heap size, used, etc. Useful for monitoring.

=== "The Terminal Output"

    ```bash
    node --prof src/index.js
    # (run for a few seconds, then Ctrl+C)
    # isolate-0xnnnnnnnnnnnn-v8.log

    node src/profiling.ts
    # Heap snapshot written: /path/to/heap-xxx.heapsnapshot
    # Used heap: 12345678
    # Total heap: 23456789
    ```

---

## Caching

### Concept (The "What")

**Caching** stores computed or fetched data for reuse. **In-memory** caches are fast but lost on restart. **Redis** provides distributed, persistent cache. **HTTP caching** uses `Cache-Control` and `ETag` to reduce redundant requests.

### Context (The "Why")

Repeated computations or API calls waste CPU and time. Caching trades memory for speed. For idempotent, read-heavy data, caching dramatically improves performance.

| Cache Type | Use Case |
|------------|----------|
| In-memory (Map, LRU) | Single-instance, fast lookup |
| Redis | Multi-instance, distributed |
| HTTP | Static assets, API responses |

=== "The Code"

    ```typescript
    // src/cache.ts - Simple LRU in-memory cache
    class LRUCache<K, V> {
      private cache = new Map<K, V>();
      constructor(private maxSize: number) {}

      get(key: K): V | undefined {
        const value = this.cache.get(key);
        if (value === undefined) return undefined;
        this.cache.delete(key);
        this.cache.set(key, value);
        return value;
      }

      set(key: K, value: V): void {
        if (this.cache.has(key)) this.cache.delete(key);
        else if (this.cache.size >= this.maxSize) {
          const first = this.cache.keys().next().value;
          if (first !== undefined) this.cache.delete(first);
        }
        this.cache.set(key, value);
      }
    }

    const userCache = new LRUCache<string, { name: string }>(100);

    export function getUser(id: string): { name: string } | undefined {
      return userCache.get(id);
    }

    export function setUser(id: string, user: { name: string }): void {
      userCache.set(id, user);
    }
    ```

    ```typescript
    // src/redis-cache.ts
    import { createClient } from 'redis';

    const client = createClient({ url: process.env['REDIS_URL'] });
    await client.connect();

    export async function getCached<T>(key: string): Promise<T | null> {
      const data = await client.get(key);
      return data ? (JSON.parse(data) as T) : null;
    }

    export async function setCached(key: string, value: unknown, ttlSeconds = 300): Promise<void> {
      await client.setEx(key, ttlSeconds, JSON.stringify(value));
    }
    ```

    ```typescript
    // src/http-cache.ts - HTTP caching in Express (complete example)
    import express, { type Request, type Response } from 'express';

    const app = express();

    app.get('/api/products', (_req: Request, res: Response) => {
      res.set('Cache-Control', 'public, max-age=60');
      res.set('ETag', '"v1"');
      res.json({ products: [] });
    });

    app.listen(3000);
    ```

=== "The Explanation"

    - **LRU** — Least Recently Used; evicts oldest when full.
    - **`Map` order** — Insertion order; delete + set moves to end.
    - **Redis `setEx`** — Set with TTL; auto-expire.
    - **`Cache-Control: max-age=60`** — Browser caches for 60 seconds.

=== "The Terminal Output"

    ```bash
    # First request - cache miss
    curl -i http://localhost:3000/api/products
    # Cache-Control: public, max-age=60
    # ETag: "v1"
    # {"products":[]}

    # Subsequent request within 60s - browser uses cache
    curl -H "If-None-Match: \"v1\"" http://localhost:3000/api/products
    # 304 Not Modified (if server supports conditional requests)
    ```

---

## Lazy Loading

### Concept (The "What")

**Lazy loading** defers loading code until it's needed. **Dynamic `import()`** returns a Promise that resolves to the module. The bundler creates a separate chunk; it loads only when the import runs. Use for routes, heavy components, or rarely-used features.

### Context (The "Why")

Loading everything upfront increases initial bundle size and parse time. Users may never visit the admin panel or settings. Lazy loading reduces initial load and improves Time to Interactive.

=== "The Code"

    ```typescript
    // React lazy loading
    import { lazy, Suspense } from 'react';

    const AdminPanel = lazy(() => import('./AdminPanel'));
    const Settings = lazy(() => import('./Settings'));

    function App() {
      return (
        <Suspense fallback={<div>Loading...</div>}>
          <Routes>
            <Route path="/admin" element={<AdminPanel />} />
            <Route path="/settings" element={<Settings />} />
          </Routes>
        </Suspense>
      );
    }
    ```

    ```typescript
    // Node.js dynamic import
    async function loadPlugin(name: string) {
      const module = await import(`./plugins/${name}.js`);
      return module.default;
    }

    const plugin = await loadPlugin('analytics');
    plugin.init();
    ```

=== "The Explanation"

    - **`lazy(() => import(...))`** — React wraps dynamic import; creates separate chunk.
    - **`Suspense`** — Shows fallback while lazy component loads.
    - **`import(\`./plugins/${name}.js\`)`** — Dynamic path; bundler may create one chunk per possible path.

=== "The Terminal Output"

    ```bash
    # React app - initial load fetches main chunk only
    # Navigating to /admin triggers dynamic import of AdminPanel chunk
    # Network tab shows: chunk-AdminPanel-abc123.js loaded on route change
    ```

---

## Code Splitting

### Concept (The "What")

**Code splitting** divides the bundle into multiple chunks. **Vendor chunks** separate libraries (React, lodash). **Route chunks** split by route. **Manual chunks** let you group specific modules. Users download only what they need for the current view.

### Context (The "Why")

A single 2MB bundle takes longer to download and parse than several 200KB chunks. Splitting improves initial load. Vendor chunks change rarely; they cache well across deployments.

=== "The Code"

    ```typescript
    // vite.config.ts
    import { defineConfig } from 'vite';
    import react from '@vitejs/plugin-react';

    const config = {
      plugins: [react()],
      build: {
        rollupOptions: {
          output: {
            manualChunks(id) {
              if (id.includes('node_modules')) {
                if (id.includes('react') || id.includes('react-dom')) return 'react';
                if (id.includes('lodash')) return 'lodash';
                return 'vendor';
              }
            },
            chunkFileNames: 'assets/[name]-[hash].js',
          },
        },
      },
    } satisfies import('vite').UserConfig;

    export default defineConfig(config);
    ```

    ```typescript
    // Vite bundle analysis
    // npm install -D rollup-plugin-visualizer
    import { visualizer } from 'rollup-plugin-visualizer';

    export default defineConfig({
      plugins: [
        react(),
        visualizer({ open: true, gzipSize: true }),
      ],
    });
    ```

=== "The Explanation"

    - **`manualChunks(id)`** — Function receives module path; return chunk name.
    - **`react` chunk** — React + ReactDOM in one chunk; cache separately.
    - **`rollup-plugin-visualizer`** — Generates treemap of bundle composition.
    - **`gzipSize: true`** — Show gzipped sizes (closer to transfer size).

=== "The Terminal Output"

    ```bash
    npm run build
    # vite v5.x.x building for production...
    # dist/assets/react-abc123.js   150.23 kB
    # dist/assets/vendor-def456.js   80.12 kB
    # dist/assets/index-ghi789.js   12.34 kB
    # (visualizer opens in browser with treemap)
    ```

---

## Database Optimization

### Concept (The "What")

**Database optimization** reduces query time and load. Techniques: **indexes** on filtered/sorted columns, **connection pooling**, **query batching**, **N+1 prevention** (e.g., eager loading), and **pagination** for large result sets.

### Context (The "Why")

Slow queries block request handling. N+1 queries (one per parent row) can generate hundreds of round-trips. Indexes turn full scans into index lookups. Connection pooling avoids per-request connection overhead.

=== "The Code"

    ```typescript
    // N+1 problem: BAD
    const users = await db.query('SELECT * FROM users');
    for (const user of users) {
      user.posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [user.id]);
    }

    // Eager loading: GOOD
    const users = await db.query(`
      SELECT u.*, p.id as post_id, p.title
      FROM users u
      LEFT JOIN posts p ON p.user_id = u.id
    `);
    const userMap = new Map();
    for (const row of users) {
      if (!userMap.has(row.id)) {
        userMap.set(row.id, { ...row, posts: [] });
      }
      if (row.post_id) {
        userMap.get(row.id).posts.push({ id: row.post_id, title: row.title });
      }
    }
    ```

    ```typescript
    // Connection pooling (example with pg)
    import { Pool } from 'pg';

    const pool = new Pool({
      connectionString: process.env['DATABASE_URL'],
      max: 20,
      idleTimeoutMillis: 30000,
    });

    const result = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
    ```

=== "The Explanation"

    - **N+1** — 1 query for users + N queries for posts = N+1 round-trips.
    - **JOIN + group** — Single query; assemble in memory.
    - **Connection pool** — Reuse connections; avoid per-request connect/disconnect.
    - **`max: 20`** — Limit concurrent connections; tune for DB capacity.

=== "The Terminal Output"

    ```bash
    # With N+1: 101 queries for 100 users
    # With JOIN: 1 query for 100 users
    # Connection pool: reuse connections, avoid per-request overhead
    ```

---

## Complete Runnable Example: Cached API

!!! ts57 "satisfies for Cache Config"
    Use `satisfies` to ensure cache configuration objects retain literal types without widening.

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';

    const cache = new Map<string, { data: unknown; expires: number }>();
    const CACHE_TTL_MS = 60_000;

    function getCached<T>(key: string): T | null {
      const entry = cache.get(key);
      if (!entry || Date.now() > entry.expires) return null;
      return entry.data as T;
    }

    function setCache(key: string, data: unknown): void {
      cache.set(key, { data, expires: Date.now() + CACHE_TTL_MS });
    }

    const app = express();

    app.get('/api/expensive', (req: Request, res: Response) => {
      const cached = getCached<{ result: number }>('expensive');
      if (cached) {
        res.set('X-Cache', 'HIT');
        return res.json(cached);
      }

      const result = { result: 42 };
      setCache('expensive', result);
      res.set('X-Cache', 'MISS');
      res.json(result);
    });

    app.listen(3000);
    ```

=== "The Explanation"

    - **`getCached`** — Returns cached data only if entry exists and hasn't expired.
    - **`setCache`** — Stores data with TTL; `expires` is `Date.now() + CACHE_TTL_MS`.
    - **`X-Cache: HIT`** — Response served from cache; no recomputation.
    - **`X-Cache: MISS`** — Cache miss; computed and stored for next request.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/api/expensive
    # X-Cache: MISS
    # {"result":42}

    curl http://localhost:3000/api/expensive
    # X-Cache: HIT
    # {"result":42}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| **Profiling** | `--prof`, `--inspect`, heap snapshots; measure before optimizing |
| **Caching** | LRU in-memory, Redis for distributed, HTTP headers for static |
| **Lazy loading** | `import()` for routes and heavy components |
| **Code splitting** | `manualChunks`, vendor chunks, route-based splits |
| **Database** | Indexes, connection pooling, avoid N+1 |

!!! tip "Measure First"
    Profile before optimizing. Optimize the hot path. Re-profile to verify improvement.

!!! abstract "Cache Invalidation"
    "There are only two hard things in Computer Science: cache invalidation and naming things." Invalidate or use short TTLs when data can change.
