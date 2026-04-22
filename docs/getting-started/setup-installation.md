# Setup & Installation

This chapter walks you through installing TypeScript 5.7+, setting up a project, and running your first TypeScript code. By the end, you will have a working environment and understand the core tools: `tsc`, `tsx`, and `ts-node`.

## Overview

TypeScript is a superset of JavaScript that adds static types. It compiles to plain JavaScript, which runs in Node.js, browsers, or any JavaScript runtime. To use TypeScript, you need:

- **Node.js** (runtime for JavaScript)
- **TypeScript compiler** (`tsc`) or a direct runner like `tsx`
- A **package manager** (`npm`, `pnpm`, or `bun`)

## What You Will Learn

- Installing Node.js and TypeScript 5.7+
- Setting up a TypeScript project with `npm init` and `tsc --init`
- Running TypeScript files with `tsx` and `ts-node`
- Understanding `tsconfig.json` basics

## Prerequisites

Basic familiarity with the command line (terminal). You should know how to navigate directories and run commands. No prior TypeScript experience is required.

---

## Installing Node.js

**Concept**: Node.js is a JavaScript runtime. TypeScript compiles to JavaScript, so you need Node.js to run the output (or to run TypeScript directly with tools like `tsx`).

**Context**: TypeScript 5.7+ works with Node.js 18+ (LTS) or Node.js 20+. Older versions may lack features like `using` declarations or modern module resolution.

=== "The Code"

    ```bash
    # Check if Node.js is installed
    node --version

    # If not installed, download from https://nodejs.org/
    # Or use a version manager like nvm:
    nvm install 20
    nvm use 20
    ```

=== "The Explanation"

    - **`node --version`**: Prints the installed version. If you see `v20.x.x` or higher, you are ready.
    - **nvm**: Node Version Manager. Lets you switch between Node.js versions. Install from [https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm).
    - **LTS**: Long-term support. Use Node.js 20 LTS for stability.

=== "The Terminal Output"

    ```
    v20.11.0
    ```

---

## Installing TypeScript

**Concept**: TypeScript is a package you install via npm. You can install it globally (available everywhere) or locally (per project). The compiler is `tsc`.

**Context**: Global installation is convenient for quick experiments. Local installation ensures each project uses a specific TypeScript version, avoiding version conflicts.

=== "The Code"

    ```bash
    # Global installation
    npm install -g typescript

    # Check version
    tsc --version

    # Or install locally in a project
    npm install --save-dev typescript
    ```

=== "The Explanation"

    - **`npm install -g typescript`**: Installs TypeScript globally. The `tsc` command is now available system-wide.
    - **`tsc --version`**: Should print `Version 5.7.x` or higher. If not, update with `npm install -g typescript@latest`.
    - **`--save-dev`**: Installs as a development dependency. Use this in projects. Run with `npx tsc` to use the local version.

=== "The Terminal Output"

    ```
    Version 5.7.2
    ```

---

## Creating a TypeScript Project

**Concept**: A TypeScript project has a `package.json` (Node.js metadata) and a `tsconfig.json` (TypeScript configuration). `npm init` creates the former; `tsc --init` creates the latter.

**Context**: `tsconfig.json` controls how the compiler works: which files to include, which ES version to target, and which strictness checks to enable. Starting with `tsc --init` gives you a sensible default.

=== "The Code"

    ```bash
    # Create a new directory and navigate into it
    mkdir my-ts-project
    cd my-ts-project

    # Initialize npm (creates package.json)
    npm init -y

    # Install TypeScript locally
    npm install --save-dev typescript

    # Create tsconfig.json
    npx tsc --init
    ```

=== "The Explanation"

    - **`npm init -y`**: Creates `package.json` with defaults. `-y` skips prompts.
    - **`npm install --save-dev typescript`**: Adds TypeScript to `devDependencies`. The project now has a local `tsc`.
    - **`npx tsc --init`**: Generates `tsconfig.json` with recommended settings. `npx` runs the local `tsc`.
    - **`tsconfig.json`**: The compiler configuration. We will explore it in [Project Configuration](project-configuration.md).

=== "The Terminal Output"

    ```
    Created a new package.json
    added 1 package
    Created a new tsconfig.json with:
      target: ES2016
      module: commonjs
      strict: true
    ```

---

## Running TypeScript Files

**Concept**: TypeScript files (`.ts`) must be compiled to JavaScript (`.js`) before Node.js can run them. You can compile with `tsc` and run with `node`, or use a tool like `tsx` or `ts-node` to run directly.

**Context**: For development, `tsx` and `ts-node` are faster: they compile in-memory and run immediately. For production, compile with `tsc` and deploy the `.js` output.

=== "The Code"

    Create a file `src/main.ts`:

    ```typescript
    // src/main.ts
    const message: string = "Hello, TypeScript!";
    console.log(message);
    ```

    Run it:

    ```bash
    # Option 1: Compile, then run
    npx tsc src/main.ts
    node src/main.js

    # Option 2: Run directly with tsx (install first)
    npm install --save-dev tsx
    npx tsx src/main.ts

    # Option 3: Run with ts-node (install first)
    npm install --save-dev ts-node
    npx ts-node src/main.ts
    ```

=== "The Explanation"

    - **`tsc src/main.ts`**: Compiles `main.ts` to `main.js` in the same directory. Then run with `node main.js`.
    - **`tsx`**: A fast TypeScript runner. No separate compilation step. Ideal for development.
    - **`ts-node`**: Another runner. Slightly slower than `tsx` but widely used. Both respect `tsconfig.json`.
    - **`npx`**: Runs the locally installed package. Use `npx tsx` instead of installing `tsx` globally.

=== "The Terminal Output"

    ```
    Hello, TypeScript!
    ```

---

## Package Managers: npm, pnpm, bun

**Concept**: Node.js has multiple package managers. `npm` is the default. `pnpm` is faster and uses less disk space. `bun` is a new runtime and package manager with built-in TypeScript support.

**Context**: All three install packages from the npm registry. Choose based on speed, disk usage, or ecosystem compatibility. For this book, examples use `npm`, but `pnpm` and `bun` commands are similar.

=== "The Code"

    ```bash
    # npm (default)
    npm install --save-dev typescript

    # pnpm (faster, uses symlinks)
    pnpm add -D typescript

    # bun (fast, built-in TypeScript)
    bun add -d typescript
    bun run src/main.ts  # No tsx needed; bun runs .ts natively
    ```

=== "The Explanation"

    - **`npm install`**: Standard. Installs to `node_modules/`.
    - **`pnpm add`**: Uses a global store and symlinks. Saves disk space. `-D` is short for `--save-dev`.
    - **`bun add`**: Bun's package manager. `-d` is `--dev`. Bun can run `.ts` files without a separate compiler.
    - **Interchangeable**: All three produce `package.json` and `node_modules`. Use what your team prefers.

=== "The Terminal Output"

    ```
    added 1 package
    ```

---

## Verifying the Setup

**Concept**: After installation, verify that `tsc`, `node`, and your runner (`tsx` or `ts-node`) work. This confirms your environment is ready.

**Context**: A quick smoke test prevents debugging later. If `tsc --version` fails, TypeScript is not installed correctly.

=== "The Code"

    ```bash
    # Check Node.js
    node --version

    # Check TypeScript
    npx tsc --version

    # Check tsx (if installed)
    npx tsx --version

    # Compile and run a test file
    echo 'const x: number = 42; console.log(x);' > test.ts
    npx tsc test.ts
    node test.js
    rm test.ts test.js
    ```

=== "The Explanation"

    - **`node --version`**: Should print `v20.x.x` or higher.
    - **`npx tsc --version`**: Should print `Version 5.7.x`.
    - **`npx tsx --version`**: Prints `tsx` version. If not installed, run `npm install --save-dev tsx`.
    - **Test file**: Creates `test.ts`, compiles to `test.js`, runs it, and cleans up. If this works, your setup is correct.

=== "The Terminal Output"

    ```
    v20.11.0
    Version 5.7.2
    tsx 4.x.x
    42
    ```

---

## Summary Table

| Tool | Purpose |
|------|---------|
| Node.js | JavaScript runtime |
| `tsc` | TypeScript compiler |
| `tsx` | Fast TypeScript runner (dev) |
| `ts-node` | TypeScript runner (dev) |
| `npm` / `pnpm` / `bun` | Package managers |
| `tsconfig.json` | Compiler configuration |
| `package.json` | Project metadata and dependencies |

!!! note "TypeScript 5.7+ Required"
    This book uses TypeScript 5.7+ features: Stage 3 decorators, `satisfies`, const type parameters, and `using` declarations. Ensure `tsc --version` shows 5.7 or higher.

!!! abstract "Development vs Production"
    Use `tsx` or `ts-node` for development. For production, compile with `tsc` and deploy the `.js` output. This separates build and runtime, improving startup time and compatibility.

---

## Next Steps

Now that TypeScript is installed, learn the fundamental types—primitives, arrays, objects—in [Basic Types](basic-types.md). Then explore how to configure the compiler in [Project Configuration](project-configuration.md).
