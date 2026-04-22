# Performance

Performance optimization in TypeScript and Node.js involves profiling, identifying bottlenecks, and applying targeted improvements. This chapter covers profiling tools, optimization techniques, V8 flags, and memory management.

## What You Will Learn

- Profiling — CPU and memory profiling tools
- Optimization — hot paths, caching, and algorithms
- V8 flags — tuning the JavaScript engine
- Memory management — garbage collection and leaks

## Prerequisites

You should understand Node.js, async/await, and basic algorithms. Familiarity with Chrome DevTools helps.

---

## Profiling

### Concept (The "What")

**Profiling** measures where your program spends time and memory. **CPU profiling** identifies hot functions. **Memory profiling** finds allocations and leaks. Node.js and Chrome DevTools provide profiling support.

### Context (The "Why")

Optimizing without profiling is guesswork. Profiling reveals the real bottlenecks. A function that seems slow might be fine; the bottleneck could be elsewhere.

### The Code

```bash
# CPU profiling: generate profile, then open in Chrome DevTools
node --prof script.js

# CPU profiling with inspector (interactive)
node --inspect script.js
# Open chrome://inspect, click "inspect", use Profiler tab

# Heap snapshot for memory
node --inspect script.js
# In DevTools: Memory tab -> Take heap snapshot
```

```typescript
// performance-profiling.ts
import v8 from 'v8';
import fs from 'fs';

// Take heap snapshot programmatically
const snapshot = v8.writeHeapSnapshot();
console.log('Heap snapshot:', snapshot);

// Get heap statistics
const stats = v8.getHeapStatistics();
console.log('Heap used:', stats.used_heap_size);
console.log('Heap total:', stats.total_heap_size);
```

### The Analysis

- **`--prof`** — Generates `isolate-*-v8.log`. Process with `--prof-process` or Chrome DevTools.
- **`--inspect`** — Enables DevTools protocol. Connect via `chrome://inspect`.
- **`v8.writeHeapSnapshot()`** — Writes heap snapshot to file. Open in DevTools Memory tab.
- **`v8.getHeapStatistics()`** — Returns heap size, used, etc. Useful for monitoring.

---

## Optimization Techniques

### Concept (The "What")

**Optimization** targets hot paths: code that runs frequently. Techniques include caching, avoiding allocations in loops, using efficient algorithms, and reducing work per iteration.

### Context (The "Why")

A 10% improvement in a hot loop that runs 1M times per second matters more than a 90% improvement in code that runs once at startup.

### The Code

```typescript
// performance-optimization.ts
const cache = new Map<string, number>();

function expensiveLookup(key: string): number {
  const cached = cache.get(key);
  if (cached !== undefined) return cached;
  const result = key.split('').reduce((a, c) => a + c.charCodeAt(0), 0);
  cache.set(key, result);
  return result;
}

// Avoid allocations in hot loop
function sumArray(arr: number[]): number {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) {
    sum += arr[i];
  }
  return sum;
}

// Use typed arrays for numeric work
const typed = new Float64Array(1000);
for (let i = 0; i < typed.length; i++) {
  typed[i] = i * 1.5;
}
```

### The Analysis

- **Caching** — Avoid recomputing. Use `Map` or LRU cache for bounded memory.
- **Avoid allocations in loops** — Reuse objects, avoid `[]` or `{}` inside hot loops.
- **Typed arrays** — `Float64Array`, `Int32Array` are faster for numeric work than regular arrays.
- **Algorithm choice** — O(n log n) sort vs O(n²) matters at scale.

---

## V8 Flags

### Concept (The "What")

**V8 flags** tune the JavaScript engine. You can increase heap size, enable optimizations, or adjust garbage collection behavior. Pass flags via `NODE_OPTIONS` or `node --flag`.

### Context (The "Why")

Default settings suit most apps. For long-running servers or memory-intensive workloads, tuning can help. Use with care; wrong settings can hurt performance.

### The Code

```bash
# Increase max old space (heap) to 4GB
NODE_OPTIONS="--max-old-space-size=4096" node app.js

# Enable optimized compilation
NODE_OPTIONS="--opt" node app.js

# Expose garbage collection for manual triggers (debugging)
NODE_OPTIONS="--expose-gc" node app.js
```

```typescript
// performance-v8.ts
if (global.gc) {
  global.gc(); // Only works with --expose-gc
}
```

### The Analysis

- **`--max-old-space-size`** — Limits heap. Default ~1.5GB on 64-bit. Increase for large apps.
- **`--opt`** — Enables optimization. Usually on by default.
- **`--expose-gc`** — Exposes `global.gc()`. Use for testing; avoid in production.
- **`NODE_OPTIONS`** — Environment variable for flags. Useful in deployment.

---

## Memory Management

### Concept (The "What")

**Garbage collection** reclaims unused memory. **Memory leaks** occur when references prevent collection. Common causes: global variables, closures holding references, event listeners not removed, and timers.

### Context (The "Why")

Node.js uses V8's GC. Long-running processes can leak memory if references accumulate. Identifying and fixing leaks improves stability.

### The Code

```typescript
// performance-memory.ts
const listeners = new Map<string, () => void>();

function addListener(id: string, fn: () => void) {
  listeners.set(id, fn);
}

function removeListener(id: string) {
  listeners.delete(id);
}

// Avoid: storing large data in closures
function createProcessor() {
  const largeData = new Array(1000000).fill(0);
  return (x: number) => x + largeData.length;
}

// Better: pass data as argument
function process(x: number, dataLength: number) {
  return x + dataLength;
}
```

### The Analysis

- **Event listeners** — Remove when done. Use `removeListener` or return unsubscribe from `on`.
- **Closures** — Can hold references to large objects. Pass only what's needed.
- **WeakMap / WeakSet** — Allow keys to be garbage-collected when no other references exist.
- **Heap snapshots** — Compare before/after to find growing objects.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Profiling | Use `--prof`, `--inspect`, heap snapshots to find bottlenecks |
| Optimization | Cache, avoid allocations in loops, use typed arrays |
| V8 flags | `--max-old-space-size` for heap; use `NODE_OPTIONS` |
| Memory | Remove listeners; avoid closure leaks; use WeakMap when appropriate |

Profile first, optimize second. Focus on hot paths. Use V8 flags sparingly. Prevent memory leaks by cleaning up references.
