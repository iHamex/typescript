# Project Configuration

This chapter explores `tsconfig.json` in depth: compiler options, module resolution, path mapping, and project references. You will learn how to configure TypeScript for strict type-checking, modern module systems, and multi-package monorepos.

## Overview

`tsconfig.json` controls the TypeScript compiler. It specifies:

- **Which files to compile** (`include`, `exclude`, `files`)
- **How to compile them** (`target`, `module`, `strict`)
- **Where to put output** (`outDir`, `declarationDir`)
- **How to resolve imports** (`moduleResolution`, `paths`, `baseUrl`)

A well-configured `tsconfig.json` catches bugs early, improves editor support, and ensures consistent builds.

## What You Will Learn

- Core compiler options: `target`, `module`, `lib`, `strict`
- Module resolution: `moduleResolution`, `paths`, `baseUrl`
- Output options: `outDir`, `declaration`, `sourceMap`
- Strict mode and type-checking flags
- Project references for monorepos
- Extending and composing configs

## Prerequisites

You should have completed [Hello TypeScript](hello-typescript.md) and understand basic TypeScript syntax. Familiarity with Node.js modules and `package.json` is helpful.

---

## Core Compiler Options

**Concept**: The `compilerOptions` section of `tsconfig.json` contains dozens of settings. The most important are `target`, `module`, `lib`, and `strict`.

**Context**: `target` determines the JavaScript version of the output. `module` determines the module system (`ESNext`, `CommonJS`, `NodeNext`). `lib` provides type definitions for built-in APIs. `strict` enables all strict checks.

=== "The Code"

    ```json
    // tsconfig.json (minimal)
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "ESNext",
        "lib": ["ES2022"],
        "outDir": "./dist",
        "rootDir": "./src",
        "strict": true
      },
      "include": ["src/**/*"],
      "exclude": ["node_modules", "dist"]
    }
    ```

=== "The Explanation"

    - **`target`**: JavaScript version for output. `ES2022` includes top-level `await`, `??=`, and class fields. Use `ESNext` for the latest features.
    - **`module`**: Module system. `ESNext` emits ES modules (`import`/`export`). `CommonJS` emits `require`/`module.exports`. `NodeNext` for Node.js ESM.
    - **`lib`**: Type definitions for built-in APIs. `ES2022` includes `Promise`, `Array`, etc. Add `DOM` for browser APIs (`document`, `window`).
    - **`outDir`**: Compiled `.js` files go here. Keeps output separate from source.
    - **`rootDir`**: Source files live here. Mirrors structure in `outDir`.
    - **`strict`**: Enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, and more. Recommended for all projects.

=== "The Terminal Output"

    N/A (configuration only)

---

## Strict Mode

**Concept**: `"strict": true` enables a suite of strict type-checking flags. Each flag can be toggled individually, but enabling all at once is best practice.

**Context**: Strict mode catches common bugs: implicit `any`, `null`/`undefined` misuse, and unsafe `this`. It makes TypeScript's type system more reliable.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "strict": true,
        // Equivalent to enabling all of these:
        // "noImplicitAny": true,
        // "strictNullChecks": true,
        // "strictFunctionTypes": true,
        // "strictBindCallApply": true,
        // "strictPropertyInitialization": true,
        // "noImplicitThis": true,
        // "alwaysStrict": true
      }
    }
    ```

    Example code that fails with strict mode:

    ```typescript
    // strict-mode-example.ts
    function greet(name) {  // Error: Parameter 'name' implicitly has 'any' type
      return `Hello, ${name}`;
    }

    let value: string | null = null;
    console.log(value.toUpperCase());  // Error: Object is possibly 'null'
    ```

=== "The Explanation"

    - **`noImplicitAny`**: Every parameter and variable must have an explicit or inferred type. No `any` by default.
    - **`strictNullChecks`**: `null` and `undefined` are separate types. You must check for them before use.
    - **`strictFunctionTypes`**: Function parameters are checked contravariantly. Prevents unsafe assignments.
    - **`strictPropertyInitialization`**: Class properties must be initialized in the constructor or with a default value.
    - **Recommendation**: Always use `"strict": true` for new projects. It prevents entire classes of bugs.

=== "The Terminal Output"

    N/A (compile-time errors)

---

## Module Resolution

**Concept**: Module resolution determines how TypeScript finds the file for `import "./foo"` or `import "lodash"`. Key options: `moduleResolution`, `baseUrl`, and `paths`.

**Context**: In Node.js, `"moduleResolution": "NodeNext"` respects `package.json` `"type": "module"` and requires file extensions in imports. In bundlers (Vite, Webpack), use `"bundler"` for automatic extension resolution.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "moduleResolution": "bundler",
        "baseUrl": ".",
        "paths": {
          "@/*": ["src/*"],
          "@components/*": ["src/components/*"]
        }
      }
    }
    ```

    Example imports:

    ```typescript
    // With paths configured:
    import { Button } from "@components/Button";
    import { formatPrice } from "@/utils";

    // Without paths:
    import { Button } from "../components/Button";
    import { formatPrice } from "./utils";
    ```

=== "The Explanation"

    - **`moduleResolution`**: Algorithm for resolving imports. `bundler` for Vite/Webpack; `NodeNext` for Node.js ESM; `Node` (legacy) for CommonJS.
    - **`baseUrl`**: Base directory for non-relative imports. `"."` means the project root.
    - **`paths`**: Maps import paths to file locations. `@/*` → `src/*`. Improves readability and avoids `../../..` chains.
    - **Bundler support**: `paths` are not rewritten in output. Your bundler must resolve them. Vite and Webpack support this via plugins or config.

=== "The Terminal Output"

    N/A (configuration only)

---

## Output Options

**Concept**: Output options control where and how the compiler writes files. Key options: `outDir`, `declaration`, `sourceMap`, and `removeComments`.

**Context**: `outDir` separates source from output. `declaration` generates `.d.ts` files for library consumers. `sourceMap` enables debugging the original `.ts` in the browser or Node.js.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "outDir": "./dist",
        "declaration": true,
        "declarationDir": "./dist/types",
        "sourceMap": true,
        "removeComments": true,
        "noEmitOnError": true
      }
    }
    ```

=== "The Explanation"

    - **`outDir`**: Compiled `.js` files go here. Mirrors `rootDir` structure.
    - **`declaration`**: Generates `.d.ts` type definition files. Required for libraries published to npm.
    - **`declarationDir`**: Separate folder for `.d.ts` files. Optional; defaults to `outDir`.
    - **`sourceMap`**: Generates `.js.map` files. Debuggers map runtime errors back to `.ts` source.
    - **`removeComments`**: Strips comments from output. Reduces file size.
    - **`noEmitOnError`**: If there are type errors, do not write output. Prevents broken `.js` files.

=== "The Terminal Output"

    ```
    src/app.ts → dist/app.js
    src/app.ts → dist/types/app.d.ts
    src/app.ts → dist/app.js.map
    ```

---

## Include, Exclude, Files

**Concept**: `include`, `exclude`, and `files` control which files the compiler processes. `include` is a glob pattern; `exclude` removes matches; `files` is an explicit list.

**Context**: By default, `tsc` compiles everything in the project. Use `include` to limit to `src/`, and `exclude` to skip `node_modules`, `dist`, and test files.

=== "The Code"

    ```json
    {
      "include": ["src/**/*"],
      "exclude": ["node_modules", "dist", "**/*.test.ts"],
      "files": ["src/index.ts"]
    }
    ```

=== "The Explanation"

    - **`include`**: Glob patterns. `src/**/*` matches all files in `src/` and subdirectories.
    - **`exclude`**: Removes matches from `include`. `node_modules` is excluded by default if `include` is specified.
    - **`files`**: Explicit list. Use for entry points or when you need precise control. Overrides `include`.
    - **Precedence**: `files` > `include` > `exclude`. If a file is in `files`, it is always included.

=== "The Terminal Output"

    N/A (configuration only)

---

## Project References

**Concept**: Project references split a large codebase into smaller projects. Each project has its own `tsconfig.json`. The root config references them. This enables incremental builds and faster compilation.

**Context**: In a monorepo with `packages/frontend` and `packages/backend`, each package is a project. The root `tsconfig.json` references both. Changes to `backend` do not recompile `frontend`.

=== "The Code"

    Root `tsconfig.json`:

    ```json
    {
      "files": [],
      "references": [
        { "path": "./packages/frontend" },
        { "path": "./packages/backend" }
      ]
    }
    ```

    `packages/frontend/tsconfig.json`:

    ```json
    {
      "compilerOptions": {
        "composite": true,
        "outDir": "./dist",
        "rootDir": "./src"
      },
      "include": ["src/**/*"]
    }
    ```

    Build:

    ```bash
    # Build all projects
    npx tsc --build

    # Build and watch
    npx tsc --build --watch
    ```

=== "The Explanation"

    - **`references`**: Array of project paths. Each must have `"composite": true`.
    - **`composite`**: Enables incremental builds. Generates `.tsbuildinfo` files to track changes.
    - **`tsc --build`**: Builds all referenced projects in dependency order. Only recompiles changed projects.
    - **Monorepo**: Use with Lerna, Nx, or Turborepo for multi-package projects.

=== "The Terminal Output"

    ```
    [12:00:00 PM] Projects in this build: 
        * packages/frontend/tsconfig.json
        * packages/backend/tsconfig.json
    [12:00:01 PM] Project 'packages/frontend' is up to date
    [12:00:01 PM] Project 'packages/backend' is up to date
    ```

---

## Extending Configurations

**Concept**: You can extend a base `tsconfig.json` with `"extends"`. The child config inherits all options and can override them. This keeps configs DRY.

**Context**: A monorepo might have a shared `tsconfig.base.json` with common settings. Each package extends it and adds package-specific options.

=== "The Code"

    `tsconfig.base.json`:

    ```json
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "ESNext",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true
      }
    }
    ```

    `packages/frontend/tsconfig.json`:

    ```json
    {
      "extends": "../../tsconfig.base.json",
      "compilerOptions": {
        "lib": ["ES2022", "DOM"],
        "jsx": "react-jsx",
        "outDir": "./dist"
      },
      "include": ["src/**/*"]
    }
    ```

=== "The Explanation"

    - **`extends`**: Path to base config (relative or npm package). Child inherits all options.
    - **Override**: Child can override any option. `lib` adds `DOM` for browser APIs.
    - **Shared base**: Define common settings once. Each package customizes as needed.
    - **npm packages**: You can extend published configs like `@tsconfig/node20/tsconfig.json`.

=== "The Terminal Output"

    N/A (configuration only)

---

## Recommended Configuration for TypeScript 5.7+

**Concept**: TypeScript 5.7+ supports Stage 3 decorators, `satisfies`, const type parameters, and `using` declarations. Your config should enable these features.

**Context**: Use `"target": "ES2022"` or higher, `"module": "ESNext"` or `"NodeNext"`, and avoid `experimentalDecorators`. This aligns with the ECMAScript standard.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "target": "ES2022",
        "module": "ESNext",
        "moduleResolution": "bundler",
        "lib": ["ES2022"],
        "outDir": "./dist",
        "rootDir": "./src",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "forceConsistentCasingInFileNames": true,
        "resolveJsonModule": true,
        "isolatedModules": true,
        "noEmitOnError": true,
        "declaration": true,
        "sourceMap": true
      },
      "include": ["src/**/*"],
      "exclude": ["node_modules", "dist"]
    }
    ```

=== "The Explanation"

    - **`target: ES2022`**: Modern JavaScript. Includes class fields, top-level `await`, `??=`. Use `ESNext` for the absolute latest.
    - **`module: ESNext`**: ES modules. Use `NodeNext` if you need Node.js ESM with file extensions.
    - **`moduleResolution: bundler`**: For Vite, Webpack. Resolves imports without extensions. Use `NodeNext` for Node.js.
    - **`strict: true`**: All strict checks. Non-negotiable for new projects.
    - **`esModuleInterop`**: Allows `import React from "react"` instead of `import * as React`. Improves CommonJS interop.
    - **`skipLibCheck`**: Skips type-checking `.d.ts` files in `node_modules`. Speeds up compilation.
    - **`resolveJsonModule`**: Allows `import config from "./config.json"`. Useful for configuration files.
    - **`isolatedModules`**: Ensures each file can be compiled independently. Required for `tsx`, `ts-node`, and bundlers.
    - **`noEmitOnError`**: Do not write output if there are type errors. Prevents broken builds.

=== "The Terminal Output"

    N/A (configuration only)

---

## Module Resolution Strategies

**Concept**: TypeScript has three module resolution strategies: `Node` (legacy), `NodeNext` (Node.js ESM), and `bundler` (Vite/Webpack). Each resolves imports differently.

**Context**: Node.js ESM requires file extensions in imports (`"./foo.js"`). Bundlers omit them. `moduleResolution` tells TypeScript which rules to apply.

=== "The Code"

    ```json
    // For Node.js ESM (package.json has "type": "module")
    {
      "compilerOptions": {
        "module": "NodeNext",
        "moduleResolution": "NodeNext"
      }
    }
    ```

    Imports with `NodeNext`:

    ```typescript
    // Must include .js extension (even though source is .ts)
    import { foo } from "./utils.js";
    ```

    ```json
    // For bundlers (Vite, Webpack)
    {
      "compilerOptions": {
        "module": "ESNext",
        "moduleResolution": "bundler"
      }
    }
    ```

    Imports with `bundler`:

    ```typescript
    // No extension needed
    import { foo } from "./utils";
    ```

=== "The Explanation"

    - **`NodeNext`**: Matches Node.js ESM behavior. Requires `.js` in imports (TypeScript maps `.js` → `.ts` during compilation). Use when targeting Node.js 18+ with ESM.
    - **`bundler`**: Assumes a bundler resolves imports. No extensions needed. Supports JSON imports, CSS modules, etc.
    - **`Node` (legacy)**: For CommonJS. Resolves `require("./foo")` to `./foo.js` or `./foo/index.js`. Use only for legacy projects.

=== "The Terminal Output"

    N/A (configuration only)

---

## Path Mapping

**Concept**: Path mapping lets you define import aliases. Instead of `import { foo } from "../../../utils"`, you write `import { foo } from "@/utils"`. The compiler resolves `@/*` to `src/*`.

**Context**: Deep directory hierarchies make imports fragile. Path mapping keeps imports stable and readable. It also enables moving files without breaking imports.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "baseUrl": ".",
        "paths": {
          "@/*": ["src/*"],
          "@components/*": ["src/components/*"],
          "@utils/*": ["src/utils/*"]
        }
      }
    }
    ```

    Example imports:

    ```typescript
    // src/pages/Home.ts
    import { Button } from "@components/Button";
    import { formatPrice } from "@utils/format";
    import { API_URL } from "@/config";
    ```

=== "The Explanation"

    - **`baseUrl`**: Base directory for path resolution. `"."` means the project root. Required when using `paths`.
    - **`paths`**: Maps import prefixes to file paths. `@/*` → `src/*`. `@components/*` → `src/components/*`.
    - **Wildcard**: `*` matches any string. `@/utils` resolves to `src/utils.ts` or `src/utils/index.ts`.
    - **Bundler config**: Your bundler (Vite, Webpack) must also resolve these paths. Vite: use `resolve.alias` in `vite.config.ts`. Webpack: use `resolve.alias` in `webpack.config.js`.

=== "The Terminal Output"

    N/A (configuration only)

---

## Declaration Files

**Concept**: Declaration files (`.d.ts`) contain type information without implementation. They are used by library consumers to get type-checking and autocomplete. The compiler generates them with `"declaration": true`.

**Context**: When you publish a library to npm, include `.d.ts` files so users get types. If you consume a library without types, you can write a `.d.ts` file or install `@types/library`.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "declaration": true,
        "declarationMap": true,
        "emitDeclarationOnly": false
      }
    }
    ```

    Input (`src/math.ts`):

    ```typescript
    export function add(a: number, b: number): number {
      return a + b;
    }
    ```

    Output (`dist/math.d.ts`):

    ```typescript
    export declare function add(a: number, b: number): number;
    ```

=== "The Explanation"

    - **`declaration: true`**: Generates `.d.ts` files alongside `.js` files.
    - **`declarationMap: true`**: Generates `.d.ts.map` for navigating from types to source in the editor.
    - **`emitDeclarationOnly: false`**: Emits both `.js` and `.d.ts`. Set to `true` to emit only types (useful for type-only packages).
    - **Library publishing**: Include `"types": "./dist/index.d.ts"` in `package.json` so consumers find your types.

=== "The Terminal Output"

    ```
    src/math.ts → dist/math.js
    src/math.ts → dist/math.d.ts
    ```

---

## Incremental Compilation

**Concept**: Incremental compilation caches type information in `.tsbuildinfo` files. Subsequent builds only recompile changed files. This speeds up large projects.

**Context**: In a project with hundreds of files, full recompilation takes seconds. Incremental mode reduces this to milliseconds for small changes.

=== "The Code"

    ```json
    {
      "compilerOptions": {
        "incremental": true,
        "tsBuildInfoFile": "./dist/.tsbuildinfo"
      }
    }
    ```

=== "The Explanation"

    - **`incremental: true`**: Enables incremental compilation. Creates `.tsbuildinfo` in `outDir`.
    - **`tsBuildInfoFile`**: Custom path for the cache file. Useful for separating build artifacts.
    - **Watch mode**: `tsc --watch` uses incremental mode automatically. Rebuilds are fast.
    - **CI/CD**: Cache `.tsbuildinfo` between builds to speed up CI.

=== "The Terminal Output"

    ```
    [12:00:00 PM] Starting incremental compilation...
    [12:00:00 PM] Found 0 errors.
    ```

---

## Extending Base Configs

**Concept**: TypeScript provides base configs for common environments: `@tsconfig/node20`, `@tsconfig/deno`, `@tsconfig/recommended`. Install and extend them to avoid manual configuration.

**Context**: Base configs encode best practices for each environment. Extending them ensures your project uses the right settings.

=== "The Code"

    ```bash
    # Install base config
    npm install --save-dev @tsconfig/node20
    ```

    `tsconfig.json`:

    ```json
    {
      "extends": "@tsconfig/node20/tsconfig.json",
      "compilerOptions": {
        "outDir": "./dist",
        "rootDir": "./src"
      },
      "include": ["src/**/*"]
    }
    ```

=== "The Explanation"

    - **`@tsconfig/node20`**: Base config for Node.js 20. Sets `target`, `module`, `lib`, and `moduleResolution` appropriately.
    - **Override**: Child config adds `outDir` and `rootDir`. All other options come from the base.
    - **Other bases**: `@tsconfig/recommended`, `@tsconfig/strictest`, `@tsconfig/deno`, `@tsconfig/react-native`.

=== "The Terminal Output"

    N/A (configuration only)

---

## Summary Table

| Option | Purpose |
|--------|---------|
| `target` | JavaScript version for output |
| `module` | Module system (`ESNext`, `CommonJS`, `NodeNext`) |
| `lib` | Type definitions for built-in APIs |
| `strict` | Enable all strict checks |
| `outDir` | Output directory for `.js` files |
| `rootDir` | Source directory |
| `moduleResolution` | How to resolve imports (`bundler`, `NodeNext`) |
| `paths` | Import path aliases |
| `declaration` | Generate `.d.ts` files |
| `sourceMap` | Generate `.js.map` for debugging |
| `incremental` | Cache for faster rebuilds |
| `composite` | Enable project references |

!!! ts57 "TypeScript 5.7+ Configuration"
    Use `"target": "ES2022"` or higher and `"module": "ESNext"` or `"NodeNext"`. Avoid `experimentalDecorators`; TypeScript 5.0+ supports Stage 3 decorators by default.

!!! note "Strict Mode"
    Always enable `"strict": true` for new projects. It catches entire classes of bugs and makes refactoring safer.

!!! danger "Avoid `any` in Config"
    Do not disable strict checks to work around type errors. Fix the errors instead. Disabling checks defeats the purpose of TypeScript.

---

## Next Steps

You now understand how to configure TypeScript. Learn how to organize code across files with [Modules](modules.md), or dive into the type system with [Basic Types](basic-types.md).
