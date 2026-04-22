# Modules

Modules let you split code across files, control what is public or private, and avoid global namespace pollution. This chapter covers ES modules, import/export syntax, namespaces (legacy), and module resolution—the foundations for structuring a TypeScript project.

## Overview

JavaScript and TypeScript use **ES modules** (ESM) as the standard for organizing code. Each file is a module. You `export` values and `import` them elsewhere. The module system determines how the compiler and runtime resolve file paths. Modern projects use ESM; TypeScript's `namespace` is legacy and mainly for ambient declarations.

## What You Will Learn

- ES module syntax: `export`, `import`, `export default`
- Re-exports and barrel files
- Type-only imports and exports
- Namespaces (when and why to avoid them)
- Module resolution: `module`, `moduleResolution`, path mapping

## Prerequisites

You should understand [Classes](classes.md) and [Objects & Interfaces](objects-interfaces.md). Familiarity with `package.json`, `tsconfig.json`, and Node.js module resolution is helpful.

---

## Export and Import Basics

**Concept**: `export` makes a value available to other modules. `import` brings it in. Each file is a module with its own scope. Only exported symbols are visible from outside.

**Context**: A `utils` module exports `formatPrice` and `parseDate`. A `main` module imports and uses them. This keeps concerns separated and enables tree-shaking.

=== "The Code"

    ```typescript
    // utils.ts
    export function formatPrice(amount: number, currency: string = "USD"): string {
      return `${currency} ${amount.toFixed(2)}`;
    }

    export const APP_NAME = "ProductCatalog";

    export type Product = {
      id: number;
      name: string;
      price: number;
    };
    ```

    ```typescript
    // main.ts
    import { formatPrice, APP_NAME, type Product } from "./utils";

    const product: Product = { id: 1, name: "Widget", price: 19.99 };
    console.log(APP_NAME, formatPrice(product.price));
    ```

=== "The Explanation"

    - **Named exports**: `export function`, `export const`, `export type`. Import with `{ formatPrice, APP_NAME, type Product }`.
    - **`type` in import**: `type Product` is a type-only import. Erased at compile time; no runtime cost. Use for types, interfaces.
    - **Relative path**: `"./utils"` resolves to `utils.ts` (or `utils/index.ts`). Omit extension; TypeScript resolves it.
    - **Module scope**: Variables in `utils.ts` not exported are private to that file.

=== "The Terminal Output"

    ```
    ProductCatalog USD 19.99
    ```

---

## Default Exports

**Concept**: A module can have one default export. Import it without curly braces. Use for the "main" thing a module provides—a class, a function, or a single config object.

**Context**: A `UserService` class might be the default export of `user-service.ts`. A React component is typically the default export of its file.

=== "The Code"

    ```typescript
    // user-service.ts
    export default class UserService {
      constructor(private apiUrl: string) {}

      async getUser(id: number): Promise<{ id: number; name: string }> {
        return { id, name: `User ${id}` };
      }
    }
    ```

    ```typescript
    // app.ts
    import UserService from "./user-service";

    const service = new UserService("https://api.example.com");
    service.getUser(1).then((user) => console.log(user.name));
    ```

=== "The Explanation"

    - **`export default`**: One per file. Import with any name: `import UserService from "./user-service"` or `import MyService from "./user-service"`.
    - **Default + named**: A file can have both. `import DefaultThing, { namedThing } from "./module"`.
    - **When to use default**: Single primary export (e.g., a React component). Named exports are easier to refactor and search.

=== "The Terminal Output"

    ```
    User 1
    ```

---

## Re-exports and Barrel Files

**Concept**: Re-exporting forwards another module's exports. A barrel file (e.g., `index.ts`) re-exports from multiple files, giving a single entry point.

**Context**: A `services` folder has `user-service.ts`, `product-service.ts`. `index.ts` re-exports both. Consumers import from `./services` instead of `./services/user-service`.

=== "The Code"

    ```typescript
    // services/user-service.ts
    export class UserService {
      getUsers(): string[] {
        return ["Alice", "Bob"];
      }
    }
    ```

    ```typescript
    // services/product-service.ts
    export class ProductService {
      getProducts(): string[] {
        return ["Widget A", "Widget B"];
      }
    }
    ```

    ```typescript
    // services/index.ts (barrel)
    export { UserService } from "./user-service";
    export { ProductService } from "./product-service";
    ```

    ```typescript
    // app.ts
    import { UserService, ProductService } from "./services";

    const userService = new UserService();
    const productService = new ProductService();
    console.log(userService.getUsers(), productService.getProducts());
    ```

=== "The Explanation"

    - **Re-export**: `export { UserService } from "./user-service"` forwards the export. No local binding needed.
    - **Barrel file**: `index.ts` is the default when importing a folder. `import ... from "./services"` resolves to `./services/index.ts`.
    - **Single entry point**: Simplifies imports. Trade-off: may pull in unused code if bundler doesn't tree-shake.

=== "The Terminal Output"

    ```
    [ 'Alice', 'Bob' ] [ 'Widget A', 'Widget B' ]
    ```

---

## Type-Only Imports and Exports

**Concept**: Types and interfaces are erased at compile time. Use `import type` and `export type` to make that explicit. Helps bundlers avoid bundling type-only modules and improves clarity.

**Context**: A shared `types.ts` exports only types. Use `import type` so the runtime never tries to load it for types.

=== "The Code"

    ```typescript
    // types.ts
    export type User = { id: number; name: string };
    export type ApiResponse<T> = { data: T; status: number };
    ```

    ```typescript
    // api.ts
    import type { User, ApiResponse } from "./types";

    async function fetchUser(id: number): Promise<ApiResponse<User>> {
      return { data: { id, name: "Alice" }, status: 200 };
    }

    export { fetchUser };
    ```

    ```typescript
    // main.ts
    import { fetchUser } from "./api";
    import type { User } from "./types";

    fetchUser(1).then((res) => {
      const user: User = res.data;
      console.log(user.name);
    });
    ```

=== "The Explanation"

    - **`import type`**: Imports only types. No runtime import; no `import "./types"` in output.
    - **`export type`**: Exports only types. Use `export type { X } from "./module"` for type-only re-exports.
    - **`import { type User }`**: Inline type-only import. Same effect as `import type { User }`.
    - **`verbatimModuleSyntax`**: TypeScript 5.0+ option that enforces `import type` for type-only imports.

=== "The Terminal Output"

    ```
    Alice
    ```

---

## Namespaces (Legacy)

**Concept**: Namespaces are TypeScript's older way to group code and avoid globals. They use `namespace` and `export` inside. Modern projects use ES modules instead; namespaces remain for ambient declarations (e.g., `*.d.ts` for libraries).

**Context**: Legacy code or global script declarations might use namespaces. When writing new code, prefer ES modules.

=== "The Code"

    ```typescript
    // legacy-namespace.ts
    namespace App {
      export interface User {
        id: number;
        name: string;
      }

      export function greet(user: User): string {
        return `Hello, ${user.name}`;
      }
    }

    const user: App.User = { id: 1, name: "Alice" };
    console.log(App.greet(user));
    ```

=== "The Explanation"

    - **`namespace App`**: Creates a global object `App` (or a module-scoped object if the file has imports/exports).
    - **`export` inside namespace**: Makes `User` and `greet` part of the public API of `App`.
    - **When to use**: Ambient declarations for third-party JS without types. For your own code, use ES modules.
    - **Avoid for new code**: Use `import`/`export` instead. Namespaces don't support tree-shaking and complicate bundling.

=== "The Terminal Output"

    ```
    Hello, Alice
    ```

---

## Module Resolution

**Concept**: Module resolution is how TypeScript finds the file for `import "./foo"` or `import "lodash"`. Key options: `module` (output format), `moduleResolution` (resolution algorithm), and `paths` (path mapping).

**Context**: In a Node.js project, you might use `"module": "NodeNext"` and `"moduleResolution": "NodeNext"` for ESM. For path aliases like `@/utils`, use `paths` in `tsconfig.json`.

=== "The Code"

    ```json
    // tsconfig.json (excerpt)
    {
      "compilerOptions": {
        "module": "ESNext",
        "moduleResolution": "bundler",
        "target": "ES2022",
        "paths": {
          "@/*": ["./src/*"]
        }
      }
    }
    ```

    ```typescript
    // With paths: import from "@/utils" resolves to ./src/utils
    import { formatPrice } from "@/utils";
    ```

=== "The Explanation"

    - **`module`**: Output format. `"ESNext"` emits ES modules; `"CommonJS"` emits `require`/`module.exports`.
    - **`moduleResolution`**: How to resolve. `"bundler"` for Vite/Webpack; `"NodeNext"` for Node.js ESM.
    - **`paths`**: Maps `@/*` to `./src/*`. `import "@/utils"` → `./src/utils.ts`. Use `baseUrl` with `paths`.
    - **`NodeNext`**: Requires file extensions in imports for ESM (e.g., `"./utils.js"`). Use for Node 18+ ESM.

=== "The Terminal Output"

    N/A (configuration only)

---

## Summary Table

| Feature | Syntax | Use Case |
|---------|--------|----------|
| Named export | `export { x }` | Multiple exports |
| Default export | `export default X` | Single primary export |
| Named import | `import { x } from "./m"` | Import specific symbols |
| Default import | `import X from "./m"` | Import default |
| Type-only import | `import type { T } from "./m"` | Types only, no runtime |
| Re-export | `export { x } from "./m"` | Barrel files |
| Namespace | `namespace N { export ... }` | Legacy, ambient declarations |

!!! note "Module vs Script"
    A file with `import` or `export` is a module. A file without either is a script (global scope). In modern TS, treat every file as a module.

!!! abstract "Path Mapping"
    `paths` in `tsconfig.json` are not rewritten in output. Your bundler (Vite, Webpack) must resolve them. Use a plugin or configure the bundler accordingly.

---

## Next Steps

You now have the core TypeScript foundations: types, functions, objects, classes, and modules. Continue with advanced topics like generics, utility types, and conditional types, or apply these concepts in a real project.
