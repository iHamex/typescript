# Streams

Node.js streams provide an efficient way to handle I/O: data flows in chunks instead of loading everything into memory. Readable, writable, and transform streams form the backbone of file handling, HTTP, and data pipelines.

## What You Will Learn

- Node.js streams — Readable, Writable, Duplex, Transform
- Readable streams — reading data in chunks
- Writable streams — writing data
- Transform streams — piping and transforming data

## Prerequisites

You should understand callbacks, Promises, and async/await. Familiarity with Node.js helps.

---

## Stream Basics

### Concept (The "What")

**Streams** are objects that let you read or write data in chunks. Instead of loading a 1GB file into memory, you process it piece by piece. **Readable** streams produce data; **Writable** streams consume it; **Transform** streams both read and write (e.g., compression).

### Context (The "Why")

Streams reduce memory usage and enable backpressure (slowing down producers when consumers are busy). File I/O, HTTP requests/responses, and data processing pipelines use streams.

=== "The Code"

    ```typescript
    // docs/advanced/examples/streams-basics.ts
    import { Readable, Writable } from 'stream';

    const readable = new Readable({
      read() {
        this.push('chunk1\n');
        this.push('chunk2\n');
        this.push(null);
      },
    });

    const writable = new Writable({
      write(chunk, _enc, cb) {
        console.log('Received:', chunk.toString());
        cb();
      },
    });

    readable.pipe(writable);
    ```

=== "The Explanation"

    - **`Readable`** — `read()` pushes data. `push(null)` signals end.
    - **`Writable`** — `write(chunk, enc, cb)` processes each chunk. Call `cb()` when done.
    - **`pipe`** — Connects readable to writable. Handles backpressure automatically.

    Run with: `npx tsx docs/advanced/examples/streams-basics.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/streams-basics.ts
    Received: chunk1

    Received: chunk2

    ```

---

## Readable Streams

### Concept (The "What")

**Readable streams** emit `data` and `end` events. You can consume them with `on('data')` or `pipe()` to a writable. `Readable.from()` creates a stream from an iterable. **`for await`** enables async iteration over stream chunks.

### Context (The "Why")

Reading large files, HTTP request bodies, or database result sets benefits from streams. Memory stays bounded. Async iteration provides a clean, Promise-based consumption pattern.

=== "The Code"

    ```typescript
    // docs/advanced/examples/streams-readable.ts
    import { Readable } from 'stream';

    const stream = Readable.from(['a', 'b', 'c']);

    async function consume() {
      for await (const chunk of stream) {
        console.log(chunk);
      }
      console.log('Done');
    }

    consume();
    ```

=== "The Explanation"

    - **`Readable.from(iterable)`** — Creates a readable from an array or async iterable.
    - **`for await`** — Async iteration over stream chunks. Each chunk is yielded as it arrives.
    - **`consume()`** — Must be called to run the async iteration; it returns a Promise. This demonstrates the recommended pattern for consuming readable streams.
    - **Alternative** — You can also use `stream.on('data', ...)` and `stream.on('end', ...)` for event-based consumption.

    Run with: `npx tsx docs/advanced/examples/streams-readable.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/streams-readable.ts
    a
    b
    c
    Done
    ```

---

## Writable Streams

### Concept (The "What")

**Writable streams** accept data via `write()` and emit `drain` when the buffer has space. `end()` signals no more writes. You can `pipe` a readable into a writable.

### Context (The "Why")

Writing to files, HTTP responses, or databases uses writable streams. Backpressure prevents memory overflow when the consumer is slow.

=== "The Code"

    ```typescript
    // docs/advanced/examples/streams-writable.ts
    import { Writable } from 'stream';

    const writable = new Writable({
      write(chunk, encoding, callback) {
        console.log('Write:', chunk.toString());
        callback();
      },
    });

    writable.write('hello\n');
    writable.write('world\n');
    writable.end();
    ```

=== "The Explanation"

    - **`write(chunk, encoding, callback)`** — Process chunk. Call `callback()` when done (or with error).
    - **`end()`** — Signals no more data. Emits `finish` when flushed.
    - **`drain`** — Emitted when buffer is empty after being full. Use to resume writing.

    Run with: `npx tsx docs/advanced/examples/streams-writable.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/streams-writable.ts
    Write: hello

    Write: world

    ```

---

## Transform Streams

### Concept (The "What")

**Transform streams** extend Duplex: they read from an upstream source and write transformed data downstream. Implement `_transform(chunk, encoding, callback)` to process each chunk.

### Context (The "Why")

Compression, encryption, parsing, and filtering are natural transform operations. Chain transforms with `pipe()` for pipelines.

=== "The Code"

    ```typescript
    // docs/advanced/examples/streams-transform.ts
    import { Transform, Readable } from 'stream';

    const upperCase = new Transform({
      transform(chunk, encoding, callback) {
        this.push(chunk.toString().toUpperCase());
        callback();
      },
    });

    const readable = Readable.from(['hello', 'world']);
    readable.pipe(upperCase).pipe(process.stdout);
    ```

=== "The Explanation"

    - **`_transform(chunk, enc, cb)`** — Process chunk. `this.push(result)` sends to downstream. Call `cb()` when done.
    - **`pipe` chain** — `readable -> upperCase -> stdout`. Each transform receives from previous, sends to next.
    - **`process.stdout`** — Writable stream. Receives transformed data.

    Run with: `npx tsx docs/advanced/examples/streams-transform.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/streams-transform.ts
    HELLOWORLD
    ```

---

## Summary

| Stream Type | Purpose |
|-------------|---------|
| Readable | Produce data in chunks |
| Writable | Consume data |
| Transform | Read, transform, write (pipeline stage) |
| Duplex | Both read and write (e.g., TCP socket) |

Streams enable efficient I/O. Use `pipe()` for simple pipelines. Use `for await` or events for custom consumption. Handle backpressure for production reliability.
