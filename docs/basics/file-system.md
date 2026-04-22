# File System

Node.js provides the `fs` module for reading and writing files. This chapter covers both callback-style and Promise-based APIs, streams for large files, and path handling with `path` and `path.join`.

## Overview

File I/O is asynchronous in Node.js. The `fs` module offers `fs.readFile`, `fs.writeFile`, and `fs.promises` for Promise-based APIs. For large files, streams avoid loading everything into memory. The `path` module handles cross-platform paths safely.

## What You Will Learn

- **Reading/writing files** — `fs.readFile`, `fs.writeFile`, and `fs.promises`
- **Streams** — `fs.createReadStream`, `fs.createWriteStream`
- **Path handling** — `path.join`, `path.resolve`, `path.basename`, `path.dirname`

## Prerequisites

You should understand async/await and Node.js basics. The examples assume Node.js 20+ and ESM.

---

## Reading and Writing Files

### Concept (The "What")

`fs.readFile(path, encoding)` reads a file into a buffer or string. `fs.writeFile(path, data)` writes data to a file. The Promise-based API lives in `fs.promises` and returns `Promise<Buffer | string>`.

### Context (The "Why")

Config files, JSON data, and logs are often read at startup or written periodically. The Promise API is simpler than callbacks. Use `encoding: 'utf8'` for text files.

=== "The Code"

    ```typescript
    // file-system-read-write.ts
    import { readFile, writeFile, mkdir } from "fs/promises";
    import { join } from "path";

    const DATA_DIR = join(process.cwd(), "data");

    async function readConfig(path: string): Promise<Record<string, unknown>> {
      const content = await readFile(path, "utf-8");
      return JSON.parse(content) as Record<string, unknown>;
    }

    async function writeLog(message: string, logPath: string): Promise<void> {
      const line = `${new Date().toISOString()} ${message}\n`;
      await writeFile(logPath, line, { flag: "a" });
    }

    async function main(): Promise<void> {
      await mkdir(DATA_DIR, { recursive: true });

      const configPath = join(DATA_DIR, "config.json");
      const defaultConfig = { port: 3000, env: "development" } satisfies Record<string, unknown>;
      await writeFile(configPath, JSON.stringify(defaultConfig, null, 2));

      try {
        const config = await readConfig(configPath);
        console.log("Config:", config);
      } catch (err) {
        console.error("Failed to read config:", err);
      }

      const logPath = join(DATA_DIR, "app.log");
      await writeLog("Application started", logPath);
      console.log("Logged to", logPath);
    }
    main();
    ```

=== "The Explanation"

    - **`fs/promises`** — Promise-based API. No callbacks.
    - **`encoding: "utf-8"`** — Returns string; omit for `Buffer`.
    - **`{ flag: "a" }`** — Append mode. Default is `"w"` (overwrite).
    - **`path.join`** — Cross-platform path joining. Avoids `path + "/" + file`.

=== "The Terminal Output"

    ```bash
    Config: { port: 3000, env: 'development' }
    Logged to /path/to/data/app.log
    ```

---

## Streams for Large Files

### Concept (The "What")

**Streams** process data in chunks instead of loading the whole file into memory. `fs.createReadStream(path)` returns a readable stream; `fs.createWriteStream(path)` returns a writable stream. Pipe them with `readable.pipe(writable)`.

### Context (The "Why")

A 1GB file would exhaust memory with `readFile`. Streams process data in configurable chunk sizes. Use for log processing, file copying, and parsing large JSON/CSV.

=== "The Code"

    ```typescript
    // file-system-streams.ts
    import { createReadStream, createWriteStream } from "fs";
    import { mkdir, writeFile } from "fs/promises";
    import { pipeline } from "stream/promises";
    import { join } from "path";

    async function copyFile(src: string, dest: string): Promise<void> {
      const read = createReadStream(src);
      const write = createWriteStream(dest);
      await pipeline(read, write);
    }

    async function countLines(path: string): Promise<number> {
      const read = createReadStream(path, { encoding: "utf-8" });
      let count = 0;
      for await (const chunk of read) {
        count += (chunk.match(/\n/g) ?? []).length;
      }
      return count;
    }

    async function main(): Promise<void> {
      const dataDir = join(process.cwd(), "data");
      await mkdir(dataDir, { recursive: true });

      const src = join(dataDir, "large.txt");
      const sampleLines = Array.from({ length: 42 }, (_, i) => `Line ${i + 1}`).join("\n");
      await writeFile(src, sampleLines);

      const dest = join(dataDir, "large-copy.txt");
      await copyFile(src, dest);
      console.log("Copied");

      const lines = await countLines(src);
      console.log("Lines:", lines);
    }
    main();
    ```

=== "The Explanation"

    - **Setup** — Creates `data/large.txt` with 42 lines before copying. No external files needed.
    - **`pipeline(read, write)`** — Pipes read stream to write stream; handles errors and cleanup.
    - **`for await (const chunk of read)`** — Async iteration over stream chunks.
    - **`{ encoding: "utf-8" }`** — Chunks as strings; otherwise `Buffer`.
    - **`chunk.match(/\n/g) ?? []`** — Count newlines in chunk; `match` returns `null` if no match.

=== "The Terminal Output"

    ```bash
    Copied
    Lines: 42
    ```

---

## Path Handling

### Concept (The "What")

The `path` module provides cross-platform path operations. `path.join(...parts)` joins segments with the correct separator. `path.resolve(...)` resolves to an absolute path. `path.basename`, `path.dirname`, and `path.extname` extract path components.

### Context (The "Why")

Windows uses `\`, Unix uses `/`. Hardcoding separators breaks. `path.join` and `path.resolve` handle this. Use them for all path construction.

!!! danger "Never Hardcode Path Separators"
    Avoid `path + "/" + file` or `"path\\to\\file"`. Use `path.join(...)` or `path.resolve(...)` so your code works on Windows, macOS, and Linux.

=== "The Code"

    ```typescript
    // file-system-paths.ts
    import { join, resolve, basename, dirname, extname } from "path";

    const projectRoot = process.cwd();
    const configPath = join(projectRoot, "config", "app.json");
    const absolutePath = resolve("config", "app.json");

    console.log("Joined:", configPath);
    console.log("Resolved:", absolutePath);
    console.log("Basename:", basename(configPath));
    console.log("Dirname:", dirname(configPath));
    console.log("Ext:", extname(configPath));

    function changeExtension(filePath: string, newExt: string): string {
      const base = basename(filePath, extname(filePath));
      return join(dirname(filePath), base + newExt);
    }
    console.log("New path:", changeExtension("/data/file.txt", ".json"));
    ```

=== "The Explanation"

    - **`join(projectRoot, "config", "app.json")`** — Joins with correct separator; normalizes.
    - **`resolve("config", "app.json")`** — Resolves relative to current directory; returns absolute.
    - **`basename(path, ext)`** — Filename; optional `ext` strips extension.
    - **`dirname`** — Directory path; `extname` — extension including dot.

=== "The Terminal Output"

    ```bash
    Joined: /path/to/project/config/app.json
    Resolved: /path/to/project/config/app.json
    Basename: app.json
    Dirname: /path/to/project/config
    Ext: .json
    New path: /data/file.json
    ```

---

## Checking Existence and Permissions

### Concept (The "What")

`fs.access(path, mode)` checks if the current process can access a file. `fs.existsSync(path)` returns a boolean for existence. Prefer `access` for async; `existsSync` is synchronous but simpler for quick checks.

### Context (The "Why")

Before reading, you may want to check if a file exists or is readable. `access` with `fs.constants.R_OK` checks read permission. `existsSync` is deprecated for new code in favor of `access` — but still widely used for existence checks.

!!! note "access vs existsSync"
    Use `access` for async code; it throws if the file doesn't exist or isn't accessible. `existsSync` is synchronous and returns a boolean—use sparingly as it blocks the event loop.

=== "The Code"

    ```typescript
    // file-system-exists.ts
    import { access, constants, mkdir, writeFile } from "fs/promises";
    import { existsSync } from "fs";
    import { join } from "path";

    async function canRead(path: string): Promise<boolean> {
      try {
        await access(path, constants.R_OK);
        return true;
      } catch {
        return false;
      }
    }

    async function main(): Promise<void> {
      const dataDir = join(process.cwd(), "data");
      await mkdir(dataDir, { recursive: true });
      const configPath = join(dataDir, "check-config.json");
      await writeFile(configPath, JSON.stringify({ port: 3000 }));

      console.log("Exists (sync):", existsSync(configPath));
      console.log("Readable:", await canRead(configPath));
    }
    main();
    ```

=== "The Explanation"

    - **`access(path, constants.R_OK)`** — Throws if not readable. Use `constants.W_OK` for write.
    - **`existsSync`** — Synchronous; use sparingly. Returns true for files and directories.
    - **`try/catch`** — `access` throws on failure; `canRead` converts to boolean.

=== "The Terminal Output"

    ```bash
    Exists (sync): true
    Readable: true
    ```

---

## Summary

| API | Use Case |
|-----|----------|
| `readFile` / `writeFile` | Small files; full content in memory |
| `createReadStream` / `createWriteStream` | Large files; streaming |
| `path.join` | Build paths cross-platform |
| `path.resolve` | Absolute paths |
| `path.basename` / `dirname` / `extname` | Path components |
| `access` | Check permissions |

!!! note "ESM vs CommonJS"
    Use `import { readFile } from "fs/promises"` for ESM. For CommonJS, `const { readFile } = require("fs/promises")`.
