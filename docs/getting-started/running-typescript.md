# Running TypeScript

This chapter covers how to run TypeScript in different environments: Node.js, browsers, and bundlers. You will learn when to compile first vs run directly, how to configure module systems, and how to integrate TypeScript into build pipelines.

## Overview

TypeScript is a compile-to-JavaScript language. The `.ts` source must become `.js` before it runs. You can:

- **Compile with `tsc`**, then run with Node.js or serve in a browser
- **Run directly** with `tsx` or `ts-node` (development)
- **Bundle with Vite, Webpack, or esbuild** (frontend)
- **Use Bun** (native TypeScript runtime)

Each approach has trade-offs: speed, compatibility, and tooling complexity.

## What You Will Learn

- Running TypeScript in Node.js (compile vs direct)
- Running TypeScript in browsers (bundlers, Vite)
- Watch mode for automatic recompilation
- Integrating with build tools
- Using Bun as a native TypeScript runtime

## Prerequisites

You should have completed [Setup & Installation](setup-installation.md) and [Hello TypeScript](hello-typescript.md). Familiarity with `npm` scripts and basic command-line usage is assumed.

---

## Running in Node.js: Compile First

**Concept**: The traditional approach is to compile `.ts` to `.js` with `tsc`, then run the output with `node`. This separates type-checking from execution.

**Context**: In production, you deploy the compiled `.js` files. The TypeScript compiler is not needed at runtime. This approach is explicit and works with any Node.js version.

=== "The Code"

    Create `src/app.ts`:

    ```typescript
    // src/app.ts
    function add(a: number, b: number): number {
      return a + b;
    }

    const result: number = add(10, 20);
    console.log(`Result: ${result}`);
    ```

    Compile and run:

    ```bash
    # Compile
    npx tsc

    # Run
    node dist/app.js
    ```

=== "The Explanation"

    - **`npx tsc`**: Reads `tsconfig.json`, compiles all files in `src/`, and writes output to `dist/`.
    - **`node dist/app.js`**: Runs the compiled JavaScript. No TypeScript involved at runtime.
    - **Separation**: Type-checking happens once; execution is fast. Good for CI/CD pipelines.

=== "The Terminal Output"

    ```
    Result: 30
    ```

---

## Running in Node.js: Direct Execution

**Concept**: Tools like `tsx` and `ts-node` compile TypeScript in-memory and run it immediately. No separate compilation step. Ideal for development.

**Context**: When iterating on code, recompiling after every change is slow. `tsx` watches files and re-runs automatically. It respects `tsconfig.json` but skips writing `.js` to disk.

=== "The Code"

    ```bash
    # Install tsx
    npm install --save-dev tsx

    # Run directly
    npx tsx src/app.ts

    # Watch mode (re-runs on file changes)
    npx tsx watch src/app.ts
    ```

=== "The Explanation"

    - **`tsx`**: Fast TypeScript runner. Uses esbuild under the hood. No `.js` output; runs in-memory.
    - **`tsx watch`**: Monitors `src/` for changes. When you save a file, it re-runs automatically.
    - **`ts-node`**: Alternative runner. Slower than `tsx` but more configurable. Install with `npm install --save-dev ts-node`.

=== "The Terminal Output"

    ```
    Result: 30
    ```

---

## Running in Browsers: Bundlers

**Concept**: Browsers do not understand TypeScript or Node.js modules. You need a bundler (Vite, Webpack, esbuild) to compile TypeScript and bundle dependencies into a single `.js` file.

**Context**: Modern frontend projects use Vite or Webpack. They handle TypeScript, JSX, CSS, and hot module replacement. Vite is faster; Webpack is more configurable.

=== "The Code"

    Create a Vite project:

    ```bash
    # Create Vite project with TypeScript template
    npm create vite@latest my-app -- --template vanilla-ts
    cd my-app

    # Install dependencies
    npm install

    # Run dev server
    npm run dev
    ```

    `src/main.ts`:

    ```typescript
    // src/main.ts
    function greet(name: string): string {
      return `Hello, ${name}!`;
    }

    document.querySelector<HTMLDivElement>('#app')!.innerHTML = `
      <h1>${greet('TypeScript')}</h1>
    `;
    ```

=== "The Explanation"

    - **Vite**: Fast dev server with hot module replacement. Compiles TypeScript on-the-fly. No `tsconfig.json` needed for basic usage (Vite provides defaults).
    - **`npm run dev`**: Starts the dev server. Open `http://localhost:5173` in a browser.
    - **`document.querySelector<HTMLDivElement>`**: Generic type argument. Tells TypeScript the element is a `div`. `!` asserts it is not `null`.
    - **Production build**: `npm run build` compiles and bundles to `dist/`. Deploy those files.

=== "The Terminal Output"

    ```
    VITE v5.x.x  ready in 200 ms

    ➜  Local:   http://localhost:5173/
    ```

---

## Watch Mode

**Concept**: Watch mode monitors files and recompiles automatically when they change. Use `tsc --watch` for the compiler or `tsx watch` for direct execution.

**Context**: During development, you edit code frequently. Watch mode eliminates the manual recompile step. It runs in the background and updates output on save.

=== "The Code"

    ```bash
    # Compile in watch mode
    npx tsc --watch

    # Or run in watch mode with tsx
    npx tsx watch src/app.ts
    ```

=== "The Explanation"

    - **`tsc --watch`**: Compiles once, then watches `src/` for changes. When you save a file, it recompiles only changed files. Faster than full recompile.
    - **`tsx watch`**: Re-runs the script on changes. Combines watch and execution.
    - **Terminal stays open**: Watch mode runs until you press `Ctrl+C`. Keep it in a separate terminal.

=== "The Terminal Output"

    ```
    [12:00:00 PM] Starting compilation in watch mode...
    [12:00:01 PM] Found 0 errors. Watching for file changes.
    ```

---

## Running with Bun

**Concept**: Bun is a new JavaScript runtime with native TypeScript support. It runs `.ts` files without a separate compiler. It also includes a package manager and bundler.

**Context**: Bun is faster than Node.js for many tasks. It supports TypeScript, JSX, and ESM out of the box. Use it if you want a single tool for runtime, package management, and bundling.

=== "The Code"

    ```bash
    # Install Bun (https://bun.sh)
    curl -fsSL https://bun.sh/install | bash

    # Run TypeScript directly
    bun run src/app.ts

    # Install dependencies
    bun install

    # Run scripts from package.json
    bun run dev
    ```

=== "The Explanation"

    - **`bun run src/app.ts`**: Runs TypeScript natively. No `tsc` or `tsx` needed. Bun transpiles on-the-fly.
    - **`bun install`**: Installs packages from `package.json`. Faster than `npm install`.
    - **Compatibility**: Bun aims for Node.js compatibility. Most npm packages work. Some Node.js APIs are not yet fully implemented.

=== "The Terminal Output"

    ```
    Result: 30
    ```

---

## Integrating with Build Tools

**Concept**: Large projects use build tools (Webpack, Rollup, esbuild) to bundle, minify, and optimize code. These tools have TypeScript loaders or plugins.

**Context**: Webpack is the most mature but slower. esbuild is extremely fast but less configurable. Rollup is ideal for libraries. Vite uses esbuild under the hood.

=== "The Code"

    Webpack example (`webpack.config.js`):

    ```javascript
    // webpack.config.js
    const path = require('path');

    module.exports = {
      entry: './src/main.ts',
      module: {
        rules: [
          {
            test: /\.ts$/,
            use: 'ts-loader',
            exclude: /node_modules/,
          },
        ],
      },
      resolve: {
        extensions: ['.ts', '.js'],
      },
      output: {
        filename: 'bundle.js',
        path: path.resolve(__dirname, 'dist'),
      },
    };
    ```

    Install and run:

    ```bash
    npm install --save-dev webpack webpack-cli ts-loader
    npx webpack
    node dist/bundle.js
    ```

=== "The Explanation"

    - **`ts-loader`**: Webpack plugin that compiles TypeScript. Respects `tsconfig.json`.
    - **`entry`**: Starting point. Webpack follows imports and bundles all dependencies.
    - **`output`**: Single `bundle.js` file. Include it in an HTML `<script>` tag.
    - **Vite alternative**: For new projects, use Vite instead. Faster and simpler. Webpack is for legacy or complex builds.

=== "The Terminal Output"

    ```
    asset bundle.js 1.2 KiB [emitted]
    webpack 5.x.x compiled successfully
    ```

---

## Summary Table

| Environment | Tool | Command | Use Case |
|-------------|------|---------|----------|
| Node.js (compile) | `tsc` + `node` | `npx tsc && node dist/main.js` | Production, CI/CD |
| Node.js (direct) | `tsx` | `npx tsx src/main.ts` | Development |
| Node.js (watch) | `tsx watch` | `npx tsx watch src/main.ts` | Live reload |
| Browser | Vite | `npm run dev` | Frontend dev server |
| Browser (build) | Vite | `npm run build` | Production bundle |
| Bun | `bun` | `bun run src/main.ts` | Native TypeScript runtime |
| Webpack | `webpack` | `npx webpack` | Complex builds, legacy |

!!! note "Development vs Production"
    Use `tsx` or `ts-node` for development. For production, compile with `tsc` and deploy the `.js` output. This avoids runtime compilation overhead.

!!! abstract "Bundlers"
    Vite is the modern default for frontend. Webpack is mature but slower. esbuild is fast but low-level. Rollup is ideal for libraries. Choose based on your project's needs.

---

## Next Steps

Learn how to configure the TypeScript compiler in depth—`strict` mode, module resolution, path mapping—in [Project Configuration](project-configuration.md).
