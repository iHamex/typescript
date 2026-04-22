# Build Tooling

Modern TypeScript projects rely on build tools to compile, bundle, and optimize code for production. This chapter covers Vite, esbuild, tsup, and build optimization strategies with complete runnable examples.

## Overview

Build tooling transforms TypeScript source into deployable artifacts. **Vite** excels at frontend apps with HMR. **esbuild** is a blazing-fast bundler written in Go. **tsup** wraps esbuild for zero-config TypeScript libraries. Each tool has distinct strengths; choosing the right one depends on your project type.

## What You Will Learn

- **Vite** — Frontend builds, plugins, and production optimization
- **esbuild** — Fast bundling for Node.js and browser targets
- **tsup** — Zero-config library builds with multiple formats
- **Build optimization** — Tree shaking, minification, and chunk splitting

## Prerequisites

You should understand TypeScript configuration, npm/pnpm scripts, and basic module systems (ESM, CommonJS). Familiarity with package.json scripts is assumed.

---

!!! abstract "Build Tool Selection"
    **Frontend SPA**: Vite. **Node.js API/CLI**: esbuild. **Publishable library**: tsup. Each tool excels in its domain.

## Vite

### Concept (The "What")

**Vite** is a build tool that uses native ES modules in development and Rollup for production. It provides instant server start, lightning-fast HMR, and optimized production builds. Vite supports TypeScript out of the box via esbuild for transpilation.

### Context (The "Why")

Traditional bundlers (Webpack) bundle everything before serving. Vite serves source files directly in dev, transforming only what's requested. Production builds use Rollup for tree shaking and code splitting. For frontend apps (React, Vue, Svelte), Vite is the modern default.

| Feature | Vite |
|---------|------|
| Dev server | Native ESM, no bundling |
| HMR | Sub-50ms updates |
| Production | Rollup-based |
| TypeScript | esbuild (dev) + Rollup plugin (prod) |

=== "The Code"

    ```bash
    npm create vite@latest my-app -- --template react-ts
    cd my-app
    npm install
    ```

    ```typescript
    // vite.config.ts
    import { defineConfig } from 'vite';
    import react from '@vitejs/plugin-react';

    export default defineConfig({
      plugins: [react()],
      build: {
        target: 'es2022',
        minify: 'esbuild',
        rollupOptions: {
          output: {
            manualChunks: {
              vendor: ['react', 'react-dom'],
            },
          },
        },
      },
    });
    ```

    ```json
    // package.json scripts
    {
      "scripts": {
        "dev": "vite",
        "build": "tsc -b && vite build",
        "preview": "vite preview"
      }
    }
    ```

=== "The Explanation"

    - **`defineConfig`** — Typed config helper; provides IDE autocomplete.
    - **`target: 'es2022'`** — Output modern syntax; smaller bundles.
    - **`manualChunks`** — Splits vendor code into a separate chunk for caching.
    - **`tsc -b && vite build`** — Type-check before build; Vite handles transpilation.

=== "The Terminal Output"

    ```bash
    npm run dev
    # VITE v5.x.x  ready in 234 ms
    # => Local:   http://localhost:5173/

    npm run build
    # vite v5.x.x building for production...
    # dist/index.html
    # dist/assets/index-abc123.js
    # dist/assets/vendor-def456.js
    ```

---

## esbuild

### Concept (The "What")

**esbuild** is an extremely fast JavaScript/TypeScript bundler written in Go. It bundles, minifies, and transpiles in one pass. It does not perform type checking—use `tsc --noEmit` separately. Ideal for Node.js apps, CLI tools, and simple bundles.

### Context (The "Why")

esbuild is 10–100x faster than Webpack or Rollup. For Node.js backends, you need bundling (to include dependencies) and transpilation (TypeScript → JavaScript). esbuild does both in milliseconds. It supports ESM and CommonJS output.

=== "The Code"

    ```bash
    npm init -y
    npm install -D esbuild typescript
    ```

    ```typescript
    // src/index.ts
    import express from 'express';

    const app = express();
    const port = process.env['PORT'] ?? 3000;

    app.get('/', (_req, res) => {
      res.json({ message: 'Hello from esbuild!' });
    });

    app.listen(port, () => {
      console.log(`Server at http://localhost:${port}`);
    });
    ```

    ```javascript
    // build.mjs (or build.js)
    import * as esbuild from 'esbuild';

    await esbuild.build({
      entryPoints: ['src/index.ts'],
      bundle: true,
      platform: 'node',
      target: 'node20',
      outfile: 'dist/index.js',
      format: 'esm',
      sourcemap: true,
      minify: true,
      external: ['express'],
    });

    console.log('Build complete');
    ```

    ```json
    // package.json
    {
      "type": "module",
      "scripts": {
        "build": "tsc --noEmit && node build.mjs",
        "start": "node dist/index.js"
      }
    }
    ```

=== "The Explanation"

    - **`platform: 'node'`** — Node.js target; handles Node built-ins.
    - **`external: ['express']`** — Excludes from bundle; Node loads at runtime.
    - **`tsc --noEmit`** — Type-check only; no emit. Run before build.
    - **`minify: true`** — Reduces output size for production.

=== "The Terminal Output"

    ```bash
    npm run build
    # Build complete

    npm start
    # Server at http://localhost:3000
    ```

---

## tsup

### Concept (The "What")

**tsup** is a zero-config bundler built on esbuild. It targets TypeScript library authors: one command produces ESM, CJS, and type declarations. No config required for typical library setups.

### Context (The "Why")

Publishing a TypeScript library requires: compiling TS → JS, generating `.d.ts`, supporting ESM and CJS. tsup does all of this with sensible defaults. It uses esbuild under the hood, so builds are fast.

| Output | tsup flag |
|--------|-----------|
| ESM | `--format esm` (default) |
| CJS | `--format cjs` |
| Both | `--format esm,cjs` |
| Types | Automatic via `tsc` |

=== "The Code"

    ```bash
    npm init -y
    npm install -D tsup typescript
    ```

    ```typescript
    // src/index.ts
    export function greet(name: string): string {
      return `Hello, ${name}!`;
    }

    export function add(a: number, b: number): number {
      return a + b;
    }
    ```

    ```json
    // package.json
    {
      "name": "my-lib",
      "type": "module",
      "main": "./dist/index.js",
      "module": "./dist/index.js",
      "types": "./dist/index.d.ts",
      "exports": {
        ".": {
          "import": "./dist/index.js",
          "require": "./dist/index.cjs",
          "types": "./dist/index.d.ts"
        }
      },
      "scripts": {
        "build": "tsup"
      },
      "devDependencies": {
        "tsup": "^8.0.0",
        "typescript": "^5.7.0"
      }
    }
    ```

    ```javascript
    // tsup.config.js (optional; tsup works without it)
    export default {
      entry: ['src/index.ts'],
      format: ['esm', 'cjs'],
      dts: true,
      clean: true,
      splitting: false,
    };
    ```

=== "The Explanation"

    - **`dts: true`** — Generates `.d.ts` files via `tsc`.
    - **`format: ['esm', 'cjs']`** — Dual package; consumers choose format.
    - **`exports`** — Modern package.json exports for conditional resolution.
    - **`splitting: false`** — Libraries typically ship a single bundle.

=== "The Terminal Output"

    ```bash
    npx tsup
    # tsup v8.x.x
    # dist/index.js
    # dist/index.cjs
    # dist/index.d.ts
    ```

---

!!! ts57 "satisfies for Vite Config"
    Use `satisfies` with config objects to ensure correct shape while preserving literal types for `manualChunks` return values.

## Build Optimization

### Concept (The "What")

**Build optimization** reduces bundle size and improves load performance. Key techniques: **tree shaking** (remove unused code), **minification** (shrink output), **code splitting** (lazy-load chunks), and **asset optimization** (compress images, fonts).

### Context (The "Why")

Smaller bundles load faster. Code splitting defers non-critical code until needed. Tree shaking eliminates dead code. These optimizations directly impact Core Web Vitals and user experience.

=== "The Code"

    ```typescript
    // vite.config.ts - Advanced optimization
    import { defineConfig } from 'vite';
    import react from '@vitejs/plugin-react';

    const buildConfig = {
      plugins: [react()],
      build: {
        target: 'es2022',
        minify: 'esbuild',
        cssMinify: true,
        rollupOptions: {
          output: {
            manualChunks(id) {
              if (id.includes('node_modules')) {
                if (id.includes('react') || id.includes('react-dom')) {
                  return 'react';
                }
                if (id.includes('lodash')) {
                  return 'lodash';
                }
                return 'vendor';
              }
            },
            chunkFileNames: 'assets/[name]-[hash].js',
            entryFileNames: 'assets/[name]-[hash].js',
            assetFileNames: 'assets/[name]-[hash][extname]',
          },
        },
        chunkSizeWarningLimit: 500,
      },
    } satisfies import('vite').UserConfig;

    export default defineConfig(buildConfig);
    ```

    ```typescript
    // Lazy loading in React
    import { lazy, Suspense } from 'react';

    const HeavyChart = lazy(() => import('./HeavyChart'));
    const AdminPanel = lazy(() => import('./AdminPanel'));

    function App() {
      return (
        <Suspense fallback={<div>Loading...</div>}>
          <HeavyChart />
          <AdminPanel />
        </Suspense>
      );
    }
    ```

=== "The Explanation"

    - **`manualChunks(id)`** — Function-based splitting; group by path.
    - **`chunkFileNames`** — Hash in filename for cache busting.
    - **`lazy(() => import(...))`** — Dynamic import; creates separate chunk.
    - **`Suspense`** — Shows fallback while lazy component loads.

=== "The Terminal Output"

    ```bash
    npm run build
    # dist/assets/react-abc123.js
    # dist/assets/lodash-def456.js
    # dist/assets/vendor-ghi789.js
    # (chunks split by manualChunks)
    ```

---

## Complete Runnable Example: Node.js API with esbuild

!!! note "Complete esbuild Setup"
    This example shows a minimal Node.js API with esbuild. Run `npm run build` then `npm start`.

=== "The Code"

    ```bash
    mkdir esbuild-api && cd esbuild-api
    npm init -y
    npm install express
    npm install -D esbuild typescript @types/express
    ```

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';

    const app = express();
    const port = process.env['PORT'] ?? 3000;

    app.use(express.json());

    app.get('/health', (_req: Request, res: Response) => {
      res.json({ status: 'ok', timestamp: new Date().toISOString() });
    });

    app.get('/items', (_req: Request, res: Response) => {
      res.json({ items: [{ id: 1, name: 'Item 1' }] });
    });

    app.listen(port, () => {
      console.log(`Server at http://localhost:${port}`);
    });
    ```

    ```javascript
    // scripts/build.mjs
    import * as esbuild from 'esbuild';

    await esbuild.build({
      entryPoints: ['src/index.ts'],
      bundle: true,
      platform: 'node',
      target: 'node20',
      outfile: 'dist/index.js',
      format: 'esm',
      sourcemap: true,
      minify: process.env['NODE_ENV'] === 'production',
      external: ['express'],
    });

    console.log('Build complete: dist/index.js');
    ```

    ```json
    // package.json
    {
      "name": "esbuild-api",
      "type": "module",
      "scripts": {
        "typecheck": "tsc --noEmit",
        "build": "npm run typecheck && node scripts/build.mjs",
        "start": "node dist/index.js"
      }
    }
    ```

=== "The Explanation"

    - **`scripts/build.mjs`** — ESM build script; esbuild bundles TypeScript to single `dist/index.js`.
    - **`external: ['express']`** — Express loaded at runtime; not bundled (smaller output).
    - **`typecheck` before build** — Ensures types are valid; esbuild does not type-check.
    - **`/health` and `/items`** — Minimal API endpoints for demonstration.

=== "The Terminal Output"

    ```bash
    npm run build
    # Build complete: dist/index.js

    npm start
    # Server at http://localhost:3000

    curl http://localhost:3000/health
    # {"status":"ok","timestamp":"2026-02-25T12:00:00.000Z"}
    ```

---

## Summary

| Tool | Best For | Key Feature |
|------|----------|-------------|
| **Vite** | Frontend apps (React, Vue) | HMR, Rollup prod builds |
| **esbuild** | Node.js, CLI, fast bundles | Speed, minimal config |
| **tsup** | TypeScript libraries | Zero-config, dual ESM/CJS |
| **Optimization** | All builds | Tree shaking, code splitting, minification |

!!! tip "Build Tool Selection"
    - **Frontend SPA**: Vite
    - **Node.js API/CLI**: esbuild
    - **Publishable library**: tsup
    - **Legacy/Webpack**: Consider migrating to Vite or esbuild

!!! abstract "Type Check Separately"
    esbuild and tsup do not type-check. Always run `tsc --noEmit` in CI and before production builds.
