# Collections

TypeScript and JavaScript offer several collection types: arrays, Sets (unique values), Maps (key-value), and WeakMap/WeakSet for weak references. This chapter covers their APIs, iteration patterns, and when to use each.

## Overview

Arrays are ordered, indexed collections. Sets store unique values with O(1) lookup. Maps store key-value pairs with any key type (including objects). WeakMap and WeakSet hold weak references—entries can be garbage-collected when keys are unreachable.

## What You Will Learn

- **Arrays** — Methods, iteration, and typed arrays
- **Sets** — Uniqueness, membership, set operations
- **Maps** — Key-value storage, object keys
- **WeakMap / WeakSet** — Weak references and use cases
- **Iteration patterns** — for-of, iterators, generators

## Prerequisites

You should understand TypeScript generics and basic data structures. Familiarity with `for` loops and callbacks is assumed.

---

## Arrays

### Concept (The "What")

Arrays are ordered, mutable lists. They support indexing, `push`, `pop`, `map`, `filter`, `reduce`, and more. TypeScript types arrays as `T[]` or `Array<T>`. Use typed arrays (`Int32Array`, etc.) for numeric performance.

### Context (The "Why")

Arrays are the default collection for ordered data. Methods like `map` and `filter` are declarative. Typed arrays are efficient for binary data and numeric computation.

=== "The Code"

    ```typescript
    // collections-arrays.ts
    const numbers: number[] = [1, 2, 3, 4, 5];
    const doubled = numbers.map((n) => n * 2);
    const evens = numbers.filter((n) => n % 2 === 0);
    const sum = numbers.reduce((a, b) => a + b, 0);

    console.log("Doubled:", doubled);
    console.log("Evens:", evens);
    console.log("Sum:", sum);

    const matrix: number[][] = [
      [1, 2],
      [3, 4],
    ];
    const flat = matrix.flat();
    console.log("Flat:", flat);

    const sparse: (number | undefined)[] = [1, , 3];
    console.log("Sparse length:", sparse.length);
    ```

=== "The Explanation"

    - **`map`** — Transform each element; returns new array.
    - **`filter`** — Keep elements matching predicate.
    - **`reduce`** — Fold to single value; initial value required.
    - **`flat`** — Flatten one level; `flat(Infinity)` for deep.
    - **Sparse arrays** — Holes (`[,]`) are valid; length counts them.

=== "The Terminal Output"

    ```bash
    Doubled: [ 2, 4, 6, 8, 10 ]
    Evens: [ 2, 4 ]
    Sum: 15
    Flat: [ 1, 2, 3, 4 ]
    Sparse length: 3
    ```

---

## Sets

### Concept (The "What")

A **Set** stores unique values. No duplicates; `add` ignores duplicates. `has`, `delete`, `size`. Iteration order is insertion order. Use for deduplication and O(1) membership checks.

### Context (The "Why")

Checking `array.includes(x)` is O(n). `set.has(x)` is O(1). Sets naturally deduplicate. Use for "seen" tracking, unique IDs, and set operations.

=== "The Code"

    ```typescript
    // collections-sets.ts
    const ids = new Set<number>([1, 2, 3, 2, 1]);
    console.log("Unique IDs:", [...ids]);

    ids.add(4);
    ids.add(2);
    console.log("After add:", ids.size);

    console.log("Has 3:", ids.has(3));
    ids.delete(3);
    console.log("Has 3:", ids.has(3));

    const setA = new Set([1, 2, 3]);
    const setB = new Set([2, 3, 4]);
    const union = new Set([...setA, ...setB]);
    const intersection = new Set([...setA].filter((x) => setB.has(x)));
    console.log("Union:", [...union]);
    console.log("Intersection:", [...intersection]);
    ```

=== "The Explanation"

    - **`new Set([1, 2, 2])`** — Duplicates removed; `Set { 1, 2 }`.
    - **`[...ids]`** — Spread to array for iteration or logging.
    - **Union** — Spread both into new Set; duplicates removed.
    - **Intersection** — Filter A by membership in B.

=== "The Terminal Output"

    ```bash
    Unique IDs: [ 1, 2, 3 ]
    After add: 4
    Has 3: true
    Has 3: false
    Union: [ 1, 2, 3, 4 ]
    Intersection: [ 2, 3 ]
    ```

---

## Maps

### Concept (The "What")

A **Map** stores key-value pairs. Keys can be any type (objects, not just strings). `set`, `get`, `has`, `delete`, `size`. Iteration yields `[key, value]` pairs. Use when keys are not strings or you need key ordering.

### Context (The "Why")

Plain objects use string keys; `obj[objRef]` stringifies. Maps use reference equality for objects. Maps preserve insertion order; objects did not (until ES2015). Use for caches, metadata, and object-keyed lookups.

=== "The Code"

    ```typescript
    // collections-maps.ts
    const cache = new Map<string, number>();
    cache.set("a", 1);
    cache.set("b", 2);
    console.log("Get a:", cache.get("a"));
    console.log("Get missing:", cache.get("c"));

    const metadata = new Map<object, string>();
    const obj = {};
    metadata.set(obj, "metadata for obj");
    console.log("Object key:", metadata.get(obj));

    for (const [key, value] of cache) {
      console.log(key, value);
    }

    const fromEntries = new Map([
      ["x", 10],
      ["y", 20],
    ]);
    console.log("From entries:", Object.fromEntries(fromEntries));
    ```

=== "The Explanation"

    - **`cache.get("c")`** — Returns `undefined` if missing.
    - **Object keys** — Maps use reference equality; `obj` as key works.
    - **`for (const [k, v] of map)`** — Iteration in insertion order.
    - **`Object.fromEntries(map)`** — Convert to plain object (string keys only).

=== "The Terminal Output"

    ```bash
    Get a: 1
    Get missing: undefined
    Object key: metadata for obj
    a 1
    b 2
    From entries: { x: 10, y: 20 }
    ```

---

## WeakMap and WeakSet

### Concept (The "What")

**WeakMap** and **WeakSet** hold weak references to keys. If nothing else references the key, it can be garbage-collected and the entry is removed. Keys must be objects. No iteration, no `size`.

### Context (The "Why")

Use when you want to attach data to objects without preventing GC. Example: caching computed properties on DOM nodes. When the node is removed, the cache entry can be collected.

=== "The Code"

    ```typescript
    // collections-weak.ts
    const weakMap = new WeakMap<object, string>();
    let obj: object | null = {};
    weakMap.set(obj, "data");
    console.log("Before GC:", weakMap.get(obj));

    obj = null;
    // Now the key is unreachable; entry may be collected
    // weakMap.get(...) would need a reference - we don't have one
    // No iteration or size - that's by design

    const weakSet = new WeakSet<object>();
    const ref = {};
    weakSet.add(ref);
    console.log("Has ref:", weakSet.has(ref));
    ```

=== "The Explanation"

    - **Keys must be objects** — Primitives cannot be weak.
    - **No iteration** — Entries can disappear during iteration.
    - **Use case** — Private data attached to objects; DOM metadata.
    - **GC** — When `obj = null`, nothing references the key; engine may collect.

=== "The Terminal Output"

    ```bash
    Before GC: data
    Has ref: true
    ```

---

## Iteration Patterns

### Concept (The "What")

Collections are iterable. Use `for...of` for values, `entries()` for key-value pairs. `keys()` and `values()` return iterators. Generators (`function*`) produce custom iterables.

### Context (The "Why")

`for...of` is cleaner than index loops. Iterators are lazy—they compute on demand. Generators enable infinite sequences and custom iteration.

=== "The Code"

    ```typescript
    // collections-iteration.ts
    const arr = [10, 20, 30];
    for (const v of arr) console.log("Array:", v);

    const map = new Map([["a", 1], ["b", 2]]);
    for (const [k, v] of map) console.log("Map:", k, v);
    for (const k of map.keys()) console.log("Key:", k);

    function* range(start: number, end: number): Generator<number> {
      for (let i = start; i < end; i++) yield i;
    }
    console.log("Range:", [...range(1, 5)]);

    const iter = arr[Symbol.iterator]();
    console.log("Manual:", iter.next(), iter.next());
    ```

=== "The Explanation"

    - **`for...of`** — Iterates values; works with any iterable.
    - **`map.entries()`** — Default iterator for Map; yields `[key, value]`.
    - **`function*`** — Generator; `yield` produces values.
    - **`Symbol.iterator`** — Protocol for custom iterables.

=== "The Terminal Output"

    ```bash
    Array: 10
    Array: 20
    Array: 30
    Map: a 1
    Map: b 2
    Key: a
    Key: b
    Range: [ 1, 2, 3, 4 ]
    Manual: { value: 10, done: false } { value: 20, done: false }
    ```

---

## Summary

| Collection | Use Case |
|------------|----------|
| Array | Ordered list; indexing; map/filter/reduce |
| Set | Unique values; O(1) membership |
| Map | Key-value; object keys; ordered |
| WeakMap | Metadata on objects; GC-friendly |
| WeakSet | Object membership; GC-friendly |

!!! note "Map vs Object"
    Use Map when keys are non-strings, when you need insertion order, or when keys might conflict with `__proto__` etc. Use object for simple string-keyed config.
