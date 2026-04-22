# Hello TypeScript

This chapter introduces TypeScript with a complete, runnable "Hello TypeScript" application. You will create a minimal project, write your first TypeScript file, and understand how the compiler transforms source code to JavaScript.

## Overview

TypeScript adds static types to JavaScript. The compiler (`tsc`) checks your code for type errors and produces JavaScript output. In this chapter, you will:

- Create a minimal TypeScript project
- Write a simple program with typed variables and functions
- Compile and run the program
- Understand the compilation process

## What You Will Learn

- How to structure a minimal TypeScript project
- The role of `tsconfig.json`
- Writing and running a "Hello TypeScript" program
- How the TypeScript compiler transforms `.ts` to `.js`

## Prerequisites

You should have Node.js and TypeScript installed. See [Setup & Installation](setup-installation.md) for instructions. Basic JavaScript knowledge (variables, functions, `console.log`) is assumed.

---

## Creating the Project

**Concept**: A TypeScript project has a `package.json` (Node.js metadata), a `tsconfig.json` (compiler settings), and a `src/` folder for source files.

**Context**: This structure separates source (`.ts`) from output (`.js`). The compiler reads `tsconfig.json` to know where to find files and how to compile them.

=== "The Code"

    ```bash
    # Create project directory
    mkdir hello-typescript
    cd hello-typescript

    # Initialize npm
    npm init -y

    # Install TypeScript
    npm install --save-dev typescript

    # Create tsconfig.json
    npx tsc --init

    # Create src directory
    mkdir src
    ```

=== "The Explanation"

    - **`npm init -y`**: Creates `package.json` with defaults. This file tracks dependencies and scripts.
    - **`npm install --save-dev typescript`**: Installs TypeScript as a development dependency. The compiler is now in `node_modules/.bin/tsc`.
    - **`npx tsc --init`**: Generates `tsconfig.json` with recommended settings. We will customize it next.
    - **`src/`**: Convention for source files. Output goes to `dist/` or `build/`.

=== "The Terminal Output"

    ```
    Created a new package.json
    added 1 package
    Created a new tsconfig.json
    ```

---

## Configuring tsconfig.json

**Concept**: `tsconfig.json` controls the compiler. Key options: `target` (JavaScript version), `module` (module system), `outDir` (output folder), and `strict` (type-checking strictness).

**Context**: For modern projects, use `"target": "ES2022"` or higher, `"module": "ESNext"`, and `"strict": true`. This enables all TypeScript features and catches more errors.

=== "The Code"

    Edit `tsconfig.json`:

    ```json
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "ESNext",
        "moduleResolution": "bundler",
        "outDir": "./dist",
        "rootDir": "./src",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "forceConsistentCasingInFileNames": true
      },
      "include": ["src/**/*"],
      "exclude": ["node_modules"]
    }
    ```

=== "The Explanation"

    - **`target`**: JavaScript version for output. `ES2022` includes modern features like top-level `await`.
    - **`module`**: Module system. `ESNext` emits ES modules (`import`/`export`). Use `NodeNext` for Node.js ESM.
    - **`moduleResolution`**: How to resolve imports. `bundler` for Vite/Webpack; `NodeNext` for Node.js.
    - **`outDir`**: Compiled `.js` files go here. Keeps output separate from source.
    - **`rootDir`**: Source files live here. Mirrors structure in `outDir`.
    - **`strict`**: Enables all strict checks (`noImplicitAny`, `strictNullChecks`, etc.). Recommended for new projects.
    - **`include`**: Files to compile. `src/**/*` means all files in `src/` and subdirectories.

=== "The Terminal Output"

    N/A (configuration only)

---

## Writing Hello TypeScript

**Concept**: A TypeScript file (`.ts`) contains JavaScript with type annotations. Variables, parameters, and return types can be typed. The compiler checks that values match their types.

**Context**: This example defines a typed function and calls it. The type annotation `: string` ensures `message` is always a string. If you pass a number, the compiler errors.

=== "The Code"

    Create `src/main.ts`:

    ```typescript
    // src/main.ts
    function greet(name: string): string {
      return `Hello, ${name}!`;
    }

    const userName: string = "TypeScript";
    const greeting: string = greet(userName);

    console.log(greeting);
    console.log("Welcome to TypeScript 5.7+");
    ```

=== "The Explanation"

    - **`name: string`**: Parameter type. `greet` accepts only strings. Passing a number is a compile error.
    - **`: string` (return type)**: Documents and enforces that `greet` returns a string.
    - **`const userName: string`**: Variable type. TypeScript infers `string` from the literal, but explicit types improve clarity.
    - **Template literal**: `` `Hello, ${name}!` `` is standard JavaScript. TypeScript checks that `name` is a string.

=== "The Terminal Output"

    N/A (not yet run)

---

## Compiling and Running

**Concept**: The compiler reads `.ts` files, checks types, and emits `.js` files. You then run the `.js` with Node.js. Alternatively, use `tsx` to skip the separate compilation step.

**Context**: Compiling first shows you the output and separates type-checking from execution. Running with `tsx` is faster for development.

=== "The Code"

    ```bash
    # Option 1: Compile with tsc, then run with node
    npx tsc
    node dist/main.js

    # Option 2: Run directly with tsx (install first)
    npm install --save-dev tsx
    npx tsx src/main.ts
    ```

=== "The Explanation"

    - **`npx tsc`**: Compiles all files in `src/` (per `tsconfig.json`) to `dist/`. Creates `dist/main.js`.
    - **`node dist/main.js`**: Runs the compiled JavaScript. No TypeScript involved at runtime.
    - **`npx tsx src/main.ts`**: Compiles and runs in one step. Faster for iterating. Still respects `tsconfig.json`.
    - **No `.js` in imports**: TypeScript resolves `import "./foo"` to `./foo.ts`. The output uses `.js` extensions (or omits them, depending on `moduleResolution`).

=== "The Terminal Output"

    ```
    Hello, TypeScript!
    Welcome to TypeScript 5.7+
    ```

---

## Understanding the Compilation Process

**Concept**: The TypeScript compiler performs three steps: parse the source, check types, and emit JavaScript. Type annotations are erased; only the JavaScript remains.

**Context**: TypeScript is a "compile-time" type system. At runtime, there are no types—just JavaScript. This means you cannot use `typeof x === MyInterface` (interfaces do not exist at runtime). Use type guards and runtime validation instead.

=== "The Code"

    Input (`src/main.ts`):

    ```typescript
    function greet(name: string): string {
      return `Hello, ${name}!`;
    }

    const userName: string = "TypeScript";
    console.log(greet(userName));
    ```

    Output (`dist/main.js`, with `target: ES2022`):

    ```javascript
    function greet(name) {
      return `Hello, ${name}!`;
    }

    const userName = "TypeScript";
    console.log(greet(userName));
    ```

=== "The Explanation"

    - **Type erasure**: `: string` annotations are removed. The output is plain JavaScript.
    - **Syntax transformation**: If `target` is older (e.g. `ES5`), modern syntax (arrow functions, `const`) is downleveled. With `ES2022`, output matches input.
    - **No runtime types**: `typeof userName` is `"string"` (JavaScript primitive), not `string` (TypeScript type). Interfaces and type aliases do not exist at runtime.

=== "The Terminal Output"

    N/A (conceptual)

---

## Adding a Script to package.json

**Concept**: `package.json` can define scripts—shortcuts for common commands. Use `npm run <script>` to execute them.

**Context**: Instead of typing `npx tsx src/main.ts` every time, define a `dev` script. This is standard practice in Node.js projects.

=== "The Code"

    Edit `package.json`:

    ```json
    {
      "name": "hello-typescript",
      "version": "1.0.0",
      "scripts": {
        "build": "tsc",
        "dev": "tsx src/main.ts",
        "start": "node dist/main.js"
      },
      "devDependencies": {
        "tsx": "^4.0.0",
        "typescript": "^5.7.0"
      }
    }
    ```

    Run:

    ```bash
    npm run build   # Compiles to dist/
    npm run start   # Runs compiled output
    npm run dev     # Runs source directly
    ```

=== "The Explanation"

    - **`"build": "tsc"`**: Compiles the project. Output goes to `dist/` (per `tsconfig.json`).
    - **`"dev": "tsx src/main.ts"`**: Runs the source file directly. Fast iteration.
    - **`"start": "node dist/main.js"`**: Runs the compiled output. Use after `npm run build`.
    - **`npm run <script>`**: Executes the command. `npm run dev` is shorter than `npx tsx src/main.ts`.

=== "The Terminal Output"

    ```
    > hello-typescript@1.0.0 dev
    > tsx src/main.ts

    Hello, TypeScript!
    Welcome to TypeScript 5.7+
    ```

---

## Summary Table

| Step | Command | Purpose |
|------|---------|---------|
| Install Node.js | `node --version` | JavaScript runtime |
| Install TypeScript | `npm install -g typescript` | Compiler (`tsc`) |
| Create project | `npm init -y` | Initialize `package.json` |
| Configure compiler | `npx tsc --init` | Generate `tsconfig.json` |
| Write source | `src/main.ts` | TypeScript code |
| Compile | `npx tsc` | Emit `.js` to `dist/` |
| Run | `node dist/main.js` | Execute compiled output |
| Run directly | `npx tsx src/main.ts` | Compile and run in one step |

!!! ts57 "TypeScript 5.7+ Features"
    TypeScript 5.7+ includes Stage 3 decorators, `satisfies`, const type parameters, and `using` declarations. Ensure your `tsconfig.json` has `"target": "ES2022"` or higher and avoid `experimentalDecorators`.

!!! note "tsx vs ts-node"
    Both run TypeScript directly. `tsx` is faster and simpler. `ts-node` has more options and is widely used in legacy projects. For new projects, prefer `tsx`.

---

## Next Steps

Learn how to run TypeScript in different environments (Node.js, browsers, bundlers) in [Running TypeScript](running-typescript.md). Then explore compiler options in depth in [Project Configuration](project-configuration.md).
