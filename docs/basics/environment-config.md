# Environment Configuration

Environment variables configure applications across environments (dev, staging, prod). This chapter covers `process.env`, dotenv for loading `.env` files, type-safe config objects, and validation with Zod.

## Overview

Environment variables are key-value pairs provided by the OS or runtime. In Node.js, `process.env` holds them. `dotenv` loads `.env` files into `process.env`. Type-safe config validates and parses variables into a typed object at startup.

## What You Will Learn

- **Environment variables** — `process.env` and typing
- **dotenv** — Loading `.env` files
- **Config management** — Centralized, validated config
- **Type-safe config** — Zod schemas for env validation

## Prerequisites

You should understand TypeScript interfaces and Zod basics. Node.js 20+ and ESM assumed.

---

## Environment Variables

### Concept (The "What")

`process.env` is an object with string values. Keys are strings; values are always strings or `undefined`. TypeScript types `process.env` as `NodeJS.ProcessEnv`, which is `{ [key: string]: string | undefined }`.

### Context (The "Why")

Different environments need different configs: database URLs, API keys, log levels. Environment variables avoid hardcoding. Use `NODE_ENV`, `PORT`, `DATABASE_URL` by convention.

=== "The Code"

    ```typescript
    // env-basics.ts
    const port = process.env.PORT ?? "3000";
    const nodeEnv = process.env.NODE_ENV ?? "development";
    const isProd = nodeEnv === "production";

    console.log("Port:", port);
    console.log("Node env:", nodeEnv);
    console.log("Is prod:", isProd);

    function getEnv(key: string): string {
      const value = process.env[key];
      if (value === undefined || value === "") {
        throw new Error(`Missing required env: ${key}`);
      }
      return value;
    }

    try {
      const apiKey = getEnv("API_KEY");
      console.log("API key loaded");
    } catch (err) {
      console.error(err instanceof Error ? err.message : err);
    }
    ```

=== "The Explanation"

    - **`process.env.PORT`** — May be `undefined`. Use `??` for default.
    - **`?? "3000"`** — Nullish coalescing for default when `undefined` or `null`.
    - **`getEnv`** — Throws if missing or empty. Use for required variables.
    - **`process.env[key]`** — Dynamic access; TypeScript doesn't narrow keys.

=== "The Terminal Output"

    ```bash
    Port: 3000
    Node env: development
    Is prod: false
    Missing required env: API_KEY
    ```

---

## dotenv

### Concept (The "What")

**dotenv** loads `.env` files into `process.env`. Call `config()` at startup. Variables in `.env` override nothing; `process.env` wins for already-set variables (e.g. from the shell).

### Context (The "Why")

Developers keep secrets in `.env` (gitignored). Production uses real env vars. dotenv makes local dev match production without hardcoding.

=== "The Code"

    ```typescript
    // env-dotenv.ts
    import { config } from "dotenv";

    config();

    const port = process.env.PORT ?? "3000";
    const dbUrl = process.env.DATABASE_URL;

    console.log("Port:", port);
    console.log("DB URL set:", !!dbUrl);
    ```

=== "The Explanation"

    - **`config()`** — Loads `.env` from current directory. Use `config({ path: ".env.local" })` for overrides.
    - **`!!dbUrl`** — Boolean: true if defined and non-empty.
    - **Load order** — Call `config()` before any code that reads `process.env`.

=== "The Terminal Output"

    ```bash
    Port: 3000
    DB URL set: true
    ```

---

## Type-Safe Config

### Concept (The "What")

A **type-safe config** object is built from env vars at startup and validated. Use a schema (Zod) to parse and coerce. Export a single `config` object; the rest of the app imports it.

### Context (The "Why")

Scattered `process.env.X` calls are fragile. A single config module validates once, provides defaults, and gives full type safety. Fail fast at startup if required vars are missing.

=== "The Code"

    ```typescript
    // env-config.ts
    import { config } from "dotenv";
    import { z } from "zod";

    config();

    const EnvSchema = z.object({
      NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
      PORT: z.coerce.number().default(3000),
      DATABASE_URL: z.string().url().optional(),
      LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
    });

    const parsed = EnvSchema.safeParse(process.env);
    if (!parsed.success) {
      console.error("Invalid env:", parsed.error.flatten());
      process.exit(1);
    }

    export const env = parsed.data;
    ```

=== "The Explanation"

    - **`z.coerce.number()`** — Converts string `"3000"` to number.
    - **`z.enum([...])`** — Only allowed values.
    - **`safeParse`** — No throw; check `success` and handle errors.
    - **`export const env`** — Single source of truth; typed as `z.infer<typeof EnvSchema>`.

=== "The Terminal Output"

    ```bash
    # On success: app continues
    # On failure: Invalid env: { ... } and process.exit(1)
    ```

---

## Config Module Pattern

### Concept (The "What")

A **config module** centralizes config and derived values. It loads env, validates, and exports typed constants. Use for database URLs, feature flags, and API endpoints.

### Context (The "Why")

Config often needs derivation: `isProd = env.NODE_ENV === "production"`, `apiUrl = env.API_URL || "https://default"`. A module keeps this logic in one place.

=== "The Code"

    ```typescript
    // env-config-module.ts
    import { config } from "dotenv";
    import { z } from "zod";

    config();

    const EnvSchema = z.object({
      NODE_ENV: z.enum(["development", "production"]).default("development"),
      PORT: z.coerce.number().default(3000),
      API_URL: z.string().url().optional(),
    });

    const parsed = EnvSchema.safeParse(process.env);
    if (!parsed.success) {
      console.error(parsed.error.message);
      process.exit(1);
    }

    const raw = parsed.data;
    export const config = {
      env: raw.NODE_ENV,
      port: raw.PORT,
      isProd: raw.NODE_ENV === "production",
      apiUrl: raw.API_URL ?? "https://api.example.com",
    } as const;
    ```

=== "The Explanation"

    - **`as const`** — Narrow types; `config.env` is `"development" | "production"`.
    - **`apiUrl`** — Derived with fallback.
    - **`isProd`** — Boolean derived from `NODE_ENV`.
    - **Single export** — Import `config`; no direct `process.env` elsewhere.

=== "The Terminal Output"

    ```bash
    # Config module loads; app uses config.port, config.apiUrl, etc.
    ```

---

## Summary

| Tool | Use Case |
|------|----------|
| `process.env` | Raw env access |
| `dotenv` | Load `.env` files |
| Zod schema | Validate and coerce env |
| Config module | Centralized, typed config |

!!! note "Never Commit .env"
    Add `.env` to `.gitignore`. Use `.env.example` with placeholder values for documentation.

!!! abstract "Fail Fast"
    Validate config at startup. Exit with a clear error if required vars are missing instead of failing later in the app.
