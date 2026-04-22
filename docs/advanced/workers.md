# Workers

Worker threads let you run JavaScript in parallel on separate threads. Unlike the single-threaded event loop, workers execute CPU-intensive code without blocking the main thread. Node.js provides `worker_threads` for this purpose.

## What You Will Learn

- Worker threads — spawning and communicating with workers
- Parallel processing — distributing work across threads
- Shared memory — `SharedArrayBuffer` and `Atomics`
- Best practices — when to use workers vs the main thread

## Prerequisites

You should understand Promises, async/await, and Node.js. Familiarity with concurrency concepts helps.

---

## Worker Threads Basics

### Concept (The "What")

**Worker threads** run in separate OS threads. Each worker has its own V8 isolate and event loop. You pass messages between the main thread and workers via `postMessage` and `on('message')`. Workers cannot access the main thread's variables directly.

### Context (The "Why")

CPU-bound tasks (crypto, image processing, heavy computation) block the event loop. Offloading to workers keeps the main thread responsive. Workers run in parallel on multi-core CPUs.

### The Code

```typescript
// main.ts
import { Worker } from 'worker_threads';

const worker = new Worker('./worker.js', { workerData: { id: 1 } });

worker.on('message', (msg) => {
  console.log('From worker:', msg);
});

worker.postMessage({ task: 'compute', value: 42 });

worker.on('error', (err) => console.error(err));
worker.on('exit', (code) => console.log('Worker exited:', code));
```

```javascript
// worker.js
const { parentPort, workerData } = require('worker_threads');

console.log('Worker data:', workerData);

parentPort.on('message', (msg) => {
  const result = msg.value * 2;
  parentPort.postMessage({ result });
});
```

### The Analysis

- **`new Worker(path, { workerData })`** — Spawns worker. `workerData` is passed at startup (cloneable only).
- **`postMessage`** — Sends data to worker. Data is structured-cloned (no functions or symbols).
- **`parentPort.on('message')`** — Worker receives messages. **`parentPort.postMessage`** — Sends back to main.
- **`workerData`** — One-time data at startup. Use `postMessage` for ongoing communication.

---

## Parallel Processing

### Concept (The "What")

**Parallel processing** distributes work across multiple workers. The main thread spawns workers, sends chunks of work, and aggregates results. Use a worker pool to avoid spawning overhead.

### Context (The "Why")

Processing large arrays, batch jobs, or multiple independent tasks benefits from parallelism. A pool reuses workers instead of creating new ones per task.

### The Code

```typescript
import { Worker } from 'worker_threads';
import { cpus } from 'os';

function runInWorker(scriptPath: string, data: unknown): Promise<unknown> {
  return new Promise((resolve, reject) => {
    const worker = new Worker(scriptPath, { workerData: data });
    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', (code) => {
      if (code !== 0) reject(new Error(`Worker exited with ${code}`));
    });
  });
}

// Example: run CPU-intensive task
// const result = await runInWorker('./compute-worker.js', { numbers: [1,2,3,4,5] });
console.log('CPUs:', cpus().length);
```

### The Analysis

- **`runInWorker`** — Wraps worker in a Promise. Resolves on `message`, rejects on `error` or non-zero exit.
- **`cpus().length`** — Number of logical CPUs. Useful for sizing worker pools.
- **Worker pool** — For production, use a pool (e.g., `worker_threads` pool or `piscina`) to reuse workers.

---

## Shared Memory

### Concept (The "What")

**SharedArrayBuffer** lets multiple threads share memory. **Atomics** provide atomic operations (add, compare-exchange) for synchronization. Use when workers need to share large data without copying.

### Context (The "Why")

Copying large arrays via `postMessage` is expensive. Shared memory avoids copying. Atomics prevent race conditions when multiple workers write to the same location.

### The Code

```typescript
// main-shared.ts
import { Worker } from 'worker_threads';

const sharedBuffer = new SharedArrayBuffer(4);
const view = new Int32Array(sharedBuffer);
view[0] = 0;

const worker = new Worker('./worker-shared.js', {
  workerData: { sharedBuffer },
});

worker.on('message', () => {
  console.log('Final value:', Atomics.load(view, 0));
});
```

```javascript
// worker-shared.js
const { parentPort, workerData } = require('worker_threads');
const view = new Int32Array(workerData.sharedBuffer);

Atomics.add(view, 0, 1);
parentPort.postMessage('done');
```

### The Analysis

- **`SharedArrayBuffer`** — Shared memory. Must be passed via `workerData` or `postMessage` (with `transferList` for transfer).
- **`Atomics.add(view, index, value)`** — Atomic add. Prevents race conditions.
- **`Atomics.load(view, index)`** — Atomic read. Ensures visibility across threads.
- **Security** — SharedArrayBuffer requires specific headers (`Cross-Origin-Opener-Policy`) in browsers. In Node.js it is available by default.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Worker threads | Separate threads; `postMessage` for communication |
| Parallel processing | Distribute work; use pools for reuse |
| Shared memory | SharedArrayBuffer + Atomics for zero-copy sharing |

Use workers for CPU-bound tasks. Use `postMessage` for communication. Use SharedArrayBuffer when workers need to share large data. Avoid workers for I/O-bound work; the event loop handles that well.
