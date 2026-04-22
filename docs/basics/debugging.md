# Debugging

Debugging TypeScript involves the Node.js debugger, VS Code integration, source maps, and understanding stack traces. This chapter covers setting breakpoints, stepping through code, and diagnosing runtime errors.

## Overview

TypeScript compiles to JavaScript. To debug, you need source maps so the debugger maps execution back to `.ts` files. Node.js has a built-in inspector; VS Code provides a rich debugging experience. Stack traces help locate errors.

## What You Will Learn

- **Node debugger** — `--inspect`, `--inspect-brk`, Chrome DevTools
- **VS Code debugging** — launch.json, breakpoints, watch
- **Source maps** — `sourceMap: true`, `sourceRoot`
- **Stack traces** — Reading, `Error.stack`, async context

## Prerequisites

You should understand TypeScript compilation and Node.js. VS Code or another debugger-capable editor is recommended.

---

## Node.js Debugger

### Concept (The "What")

Node.js includes the V8 inspector. Run with `node --inspect script.js` to enable remote debugging. Use `--inspect-brk` to pause before the first line. Connect with Chrome DevTools (`chrome://inspect`) or VS Code.

### Context (The "Why")

`console.log` is limited. A debugger lets you pause execution, inspect variables, and step through code. Essential for async flows and complex state.

=== "The Code"

    ```typescript
    // debugging-node.ts
    function factorial(n: number): number {
      if (n <= 1) return 1;
      return n * factorial(n - 1);
    }

    async function fetchData(): Promise<string> {
      await new Promise((r) => setTimeout(r, 100));
      return "data";
    }

    async function main(): Promise<void> {
      const result = factorial(5);
      console.log("Factorial:", result);

      const data = await fetchData();
      console.log("Data:", data);
    }
    main();
    ```

=== "The Explanation"

    - **Run with inspector**: `node --inspect dist/debugging-node.js` or `npx tsx --inspect debugging-node.ts`
    - **Breakpoint** — Add `debugger;` statement to pause, or set in DevTools/VS Code.
    - **`--inspect-brk`** — Pauses before first line; useful for startup debugging.
    - **Chrome** — Open `chrome://inspect`, click "inspect" under Remote Target.

=== "The Terminal Output"

    ```bash
    # Run: npx tsx --inspect debugging-node.ts
    Debugger listening on ws://127.0.0.1:9229/...
    Factorial: 120
    Data: data
    ```

---

## VS Code Debugging

### Concept (The "What")

VS Code integrates with the Node debugger. Create `.vscode/launch.json` with a Node launch config. Set `"program"` to your entry file, `"preLaunchTask"` for build. Use breakpoints, variables panel, and watch expressions.

### Context (The "Why")

VS Code provides a unified UI: set breakpoints by clicking, inspect variables, step over/into/out. No switching to Chrome. Works with ts-node, tsx, and compiled output.

=== "The Code"

    ```json
    // .vscode/launch.json
    {
      "version": "0.2.0",
      "configurations": [
        {
          "name": "Debug TS",
          "type": "node",
          "request": "launch",
          "runtimeExecutable": "npx",
          "runtimeArgs": ["tsx", "${workspaceFolder}/docs/basics/debugging-node.ts"],
          "console": "integratedTerminal",
          "skipFiles": ["<node_internals>/**"]
        },
        {
          "name": "Debug Current File",
          "type": "node",
          "request": "launch",
          "program": "${file}",
          "runtimeExecutable": "npx",
          "runtimeArgs": ["tsx", "${file}"],
          "console": "integratedTerminal"
        }
      ]
    }
    ```

=== "The Explanation"

    - **`runtimeExecutable: "npx"`** — Use npx to run tsx.
    - **`runtimeArgs`** — Arguments to npx: `tsx` and the file path.
    - **`${file}`** — Current editor file; debug any file.
    - **`skipFiles`** — Don't step into Node internals.

=== "The Terminal Output"

    ```bash
    # Press F5; debugger starts; execution pauses at breakpoints
    ```

---

## Source Maps

### Concept (The "What")

**Source maps** map compiled JavaScript back to TypeScript. The compiler emits `.map` files when `sourceMap: true`. The debugger uses them to show `.ts` lines and variables. Set `sourceRoot` if output structure differs.

### Context (The "Why")

Without source maps, the debugger shows `.js` and compiled code. With them, breakpoints and stack traces reference your `.ts` source. Essential for productive debugging.

=== "The Code"

    ```json
    // tsconfig.json excerpt
    {
      "compilerOptions": {
        "sourceMap": true,
        "outDir": "dist",
        "rootDir": "src"
      }
    }
    ```

=== "The Explanation"

    - **`sourceMap: true`** — Emits `file.js.map` alongside `file.js`.
    - **`rootDir`** — Source root; maps use relative paths from here.
    - **tsx/ts-node** — Often generate inline source maps; no separate file.
    - **Bundlers** — Vite, esbuild can generate source maps; check config.

=== "The Terminal Output"

    ```bash
    # After tsc: dist/foo.js and dist/foo.js.map
    # Debugger shows src/foo.ts when paused
    ```

---

## Stack Traces

### Concept (The "What")

A **stack trace** shows the call sequence when an error occurred. `Error.stack` is a string with function names and locations. Async errors may have truncated stacks; use `Error.captureStackTrace` or async context for full traces.

### Context (The "Why")

Stack traces point to the failing line. Parse them to extract file, line, column. In production, symbolicate minified traces with source maps.

=== "The Code"

    ```typescript
    // debugging-stack.ts
    function a(): void {
      b();
    }
    function b(): void {
      c();
    }
    function c(): void {
      throw new Error("Boom");
    }

    try {
      a();
    } catch (err) {
      console.error(err instanceof Error ? err.stack : err);
    }

    function parseStack(stack: string): { file: string; line: number }[] {
      return stack
        .split("\n")
        .slice(1)
        .map((line) => {
          const match = line.match(/at\s+(?:.*\s+)?\(?(.+):(\d+):(\d+)\)?/);
          return match ? { file: match[1], line: parseInt(match[2], 10) } : null;
        })
        .filter((x): x is { file: string; line: number } => x !== null);
    }
    ```

=== "The Explanation"

    - **`err.stack`** — Multi-line string; first line is message, rest are stack.
    - **Format** — `at functionName (file:line:col)` or `at file:line:col`.
    - **`slice(1)`** — Skip "Error: Boom" line.
    - **Async** — Promises may show only async boundary; use `async_hooks` or `AsyncLocalStorage` for context.

=== "The Terminal Output"

    ```bash
    Error: Boom
        at c (debugging-stack.ts:8:9)
        at b (debugging-stack.ts:5:10)
        at a (debugging-stack.ts:2:10)
        at Object.<anonymous> (debugging-stack.ts:12:5)
    ```

---

## Summary

| Tool | Use Case |
|------|----------|
| `--inspect` | Enable Node debugger |
| `--inspect-brk` | Pause before first line |
| VS Code launch.json | Integrated debugging |
| sourceMap | Map JS back to TS |
| Error.stack | Parse stack traces |

!!! note "tsx for Debugging"
    `npx tsx file.ts` runs TypeScript directly with source maps. No separate compile step; ideal for debugging.

!!! abstract "Async Stack Traces"
    Node.js 16+ improves async stack traces. For full context, ensure `--async-stack-traces` or use the default in recent Node versions.
