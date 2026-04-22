# Event Emitters

Event emitters enable decoupled, event-driven communication. Node.js provides `EventEmitter`, and TypeScript can add strong typing for event names and payloads.

## What You Will Learn

- EventEmitter basics
- Typed events — type-safe event names and payloads
- Pub/sub patterns

## Prerequisites

You should understand callbacks and generics. Familiarity with Node.js helps.

---

## EventEmitter Basics

### Concept (The "What")

**EventEmitter** implements the observer pattern. Objects emit named events; listeners subscribe. When emitted, listeners are called with the payload.

### Context (The "Why")

Event emitters decouple components. Used for HTTP servers, streams, WebSockets, and custom events.

=== "The Code"

    ```typescript
    // docs/advanced/examples/event-emitters-basics.ts
    import { EventEmitter } from 'events';

    const emitter = new EventEmitter();

    emitter.on('user:created', (user: { id: string; name: string }) => {
      console.log('User created:', user.name);
    });

    emitter.emit('user:created', { id: '1', name: 'Alice' });

    emitter.once('init', () => console.log('Init once'));
    emitter.emit('init');
    emitter.emit('init');
    ```

=== "The Explanation"

    - **`on`** — Registers listener. **`emit`** — Emits with payload. **`once`** — Runs once.
    - **Untyped** — EventEmitter does not enforce event names or payload types.

    Run with: `npx tsx docs/advanced/examples/event-emitters-basics.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/event-emitters-basics.ts
    User created: Alice
    Init once
    ```

---

## Typed Event Emitters

### Concept (The "What")

A typed emitter maps event names to payload types. `emit` only accepts valid events and correct payloads.

### Context (The "Why")

Typed emitters catch payload and name errors at compile time. No more passing the wrong object shape or misspelling event names.

=== "The Code"

    ```typescript
    // docs/advanced/examples/event-emitters-typed.ts
    import { EventEmitter } from 'events';

    interface AppEvents {
      'user:created': { id: string; name: string };
      'user:deleted': string;
    }

    class TypedEventEmitter extends EventEmitter {
      emit<K extends keyof AppEvents>(
        event: K,
        ...args: AppEvents[K] extends void ? [] : [AppEvents[K]]
      ): boolean {
        return super.emit(event, ...args);
      }
      on<K extends keyof AppEvents>(
        event: K,
        listener: (payload: AppEvents[K]) => void
      ): this {
        return super.on(event, listener as (...args: unknown[]) => void);
      }
    }

    const emitter = new TypedEventEmitter();
    emitter.on('user:created', (user) => console.log(user.name));
    emitter.emit('user:created', { id: '1', name: 'Alice' });
    ```

=== "The Explanation"

    - **`AppEvents`** — Map of event names to payload types.
    - **`emit<K extends keyof AppEvents>`** — Generic over event name. Args match payload.
    - **`on<K>`** — Listener receives typed payload.

    Run with: `npx tsx docs/advanced/examples/event-emitters-typed.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/event-emitters-typed.ts
    Alice
    ```

---

## Pub/Sub Pattern

### Concept (The "What")

Pub/sub separates publishers from subscribers. A central bus routes messages. Multiple subscribers can receive the same event.

### Context (The "Why")

Decouples publishers from subscribers. Use when multiple components need to react to the same events. Always unsubscribe to prevent memory leaks.

=== "The Code"

    ```typescript
    // docs/advanced/examples/event-emitters-pubsub.ts
    type Listener<T> = (payload: T) => void;

    class EventBus<Events extends Record<string, unknown>> {
      private listeners = new Map<keyof Events, Set<Listener<unknown>>>();

      on<K extends keyof Events>(event: K, listener: Listener<Events[K]>): () => void {
        if (!this.listeners.has(event)) this.listeners.set(event, new Set());
        this.listeners.get(event)!.add(listener as Listener<unknown>);
        return () => this.off(event, listener);
      }

      off<K extends keyof Events>(event: K, listener: Listener<Events[K]>): void {
        this.listeners.get(event)?.delete(listener as Listener<unknown>);
      }

      emit<K extends keyof Events>(event: K, payload: Events[K]): void {
        this.listeners.get(event)?.forEach((fn) => (fn as Listener<Events[K]>)(payload));
      }
    }

    interface BusEvents {
      log: { level: string; message: string };
    }
    const bus = new EventBus<BusEvents>();
    const unsub = bus.on('log', (p) => console.log(`[${p.level}] ${p.message}`));
    bus.emit('log', { level: 'info', message: 'Hello' });
    unsub();
    ```

=== "The Explanation"

    - **`on` returns unsubscribe** — Prevents memory leaks.
    - **`EventBus<Events>`** — Generic over event map. Same typed pattern.

    Run with: `npx tsx docs/advanced/examples/event-emitters-pubsub.ts`

=== "The Terminal Output"

    ```bash
    $ npx tsx docs/advanced/examples/event-emitters-pubsub.ts
    [info] Hello
    ```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| EventEmitter | `on`, `emit`, `once`; built-in but untyped |
| Typed events | Map event names to payload types |
| Pub/sub | Central bus; unsubscribe for cleanup |

Use typed emitters to catch payload and name errors at compile time. Always unsubscribe to prevent memory leaks.
