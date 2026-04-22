# React Fundamentals

React is a library for building user interfaces. It uses **components**—reusable pieces of UI—that receive **props** (inputs) and manage **state** (internal data that changes over time). **Hooks** like `useState` and `useEffect` let you add state and side effects to function components.

## Overview

React components are functions (or classes) that return JSX—a syntax that looks like HTML but compiles to JavaScript. Components can be composed, nested, and reused. State drives re-renders: when state changes, React updates the DOM efficiently.

## What You Will Learn

- **Components** — Function components, JSX, and composition
- **Props** — Passing data from parent to child
- **State** — `useState` for local, mutable data
- **Hooks** — `useState`, `useEffect` for lifecycle and side effects
- A complete runnable counter and todo app

## Prerequisites

You should understand JavaScript (functions, arrays, objects) and basic HTML. Familiarity with npm and a terminal is assumed.

---

## Components

!!! abstract "Components Are Functions"
    Every React component is a function that returns JSX. The function receives props and returns a tree of elements that React renders to the DOM.

### Concept (The "What")

A **component** is a function that returns JSX. It can be as simple as a heading or as complex as a full page. Components are the building blocks of a React app.

### Context (The "Why")

Breaking the UI into components makes code reusable, testable, and easier to reason about. Instead of one giant file, you compose small, focused pieces.

=== "The Code"

    ```tsx
    // src/App.tsx
    import React from 'react';

    function Greeting() {
      return <h1>Hello, React!</h1>;
    }

    function Button() {
      return <button>Click me</button>;
    }

    function App() {
      return (
        <div>
          <Greeting />
          <Button />
        </div>
      );
    }

    export default App;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`function Greeting()`** — A component is a function that returns JSX.
    - **`<h1>Hello, React!</h1>`** — JSX looks like HTML but is JavaScript. It compiles to `React.createElement('h1', null, 'Hello, React!')`.
    - **`<Greeting />`** — Components are used like HTML tags. React renders the return value of `Greeting`.
    - **`<div>...</div>`** — JSX requires a single root element. A `div` wraps multiple children.

---

## Props

### Concept (The "What")

**Props** are inputs passed from a parent component to a child. They are read-only. Props let you customize how a component renders.

### Context (The "Why")

Without props, every component would be static. Props enable reuse: the same `Button` can show different text; the same `Card` can display different content.

=== "The Code"

    ```tsx
    // src/App.tsx
    import React from 'react';

    function Greeting({ name }: { name: string }) {
      return <h1>Hello, {name}!</h1>;
    }

    function Button({ label, onClick }: { label: string; onClick: () => void }) {
      return <button onClick={onClick}>{label}</button>;
    }

    function App() {
      return (
        <div>
          <Greeting name="Alice" />
          <Button label="Submit" onClick={() => alert('Clicked!')} />
        </div>
      );
    }

    export default App;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`{ name }: { name: string }`** — Destructuring props and typing them. `name` is a required string.
    - **`{name}`** — Curly braces in JSX embed JavaScript expressions.
    - **`onClick={onClick}`** — Event handlers are passed as props. Use camelCase: `onClick`, not `onclick`.
    - **`label` and `onClick`** — Props can be primitives, functions, or objects.

---

## State with useState

!!! danger "Never Mutate State Directly"
    Always use the setter from `useState`. Mutating state directly (e.g. `count++`) will not trigger a re-render and can cause bugs.

### Concept (The "What")

**State** is data that changes over time and triggers re-renders. `useState` returns the current value and a setter. When you call the setter, React re-renders the component with the new value.

### Context (The "Why")

Static props are not enough for interactive UIs. A counter needs to remember its count; a form needs to track input. State holds that mutable data and keeps the UI in sync.

=== "The Code"

    ```tsx
    // src/Counter.tsx
    import React, { useState } from 'react';

    function Counter() {
      const [count, setCount] = useState(0);

      return (
        <div>
          <p>Count: {count}</p>
          <button onClick={() => setCount(count + 1)}>Increment</button>
          <button onClick={() => setCount(count - 1)}>Decrement</button>
        </div>
      );
    }

    export default Counter;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`useState(0)`** — Returns `[value, setter]`. The initial value is `0`.
    - **`const [count, setCount]`** — Destructuring. `count` is the current value; `setCount` updates it.
    - **`setCount(count + 1)`** — Calling the setter triggers a re-render. React batches updates for performance.
    - **Never mutate state directly** — Use the setter. `count++` would not trigger a re-render.

---

## useEffect for Side Effects

### Concept (The "What")

**Side effects** are operations that reach outside the component: fetching data, subscribing to events, or manipulating the DOM. `useEffect` runs after render and can optionally clean up when the component unmounts or when dependencies change.

### Context (The "Why")

Rendering should be pure. Side effects belong in `useEffect`. Without it, you would run fetches or subscriptions on every render, causing bugs and performance issues.

=== "The Code"

    ```tsx
    // src/Timer.tsx
    import React, { useState, useEffect } from 'react';

    function Timer() {
      const [seconds, setSeconds] = useState(0);

      useEffect(() => {
        const id = setInterval(() => {
          setSeconds((s) => s + 1);
        }, 1000);
        return () => clearInterval(id);
      }, []);

      return <p>Elapsed: {seconds} seconds</p>;
    }

    export default Timer;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`useEffect(() => { ... }, [])`** — Runs after the first render. Empty dependency array `[]` means "run once."
    - **`setSeconds((s) => s + 1)`** — Functional update: use the previous state to compute the next. Safer when updates depend on prior state.
    - **`return () => clearInterval(id)`** — Cleanup function. Runs when the component unmounts or before the effect runs again. Prevents memory leaks.
    - **Dependencies** — `[seconds]` would run the effect whenever `seconds` changes. `[]` runs only on mount.

---

## Complete Example: Todo List

!!! ts57 "Using satisfies for Object Validation"
    The `satisfies` operator ensures an object matches a type without widening. When adding a new todo, `{ id, text, done } satisfies Todo` validates the shape at compile time while preserving literal inference.

### Concept (The "What")

A todo list combines components, props, state, and effects. It demonstrates a realistic pattern: local state for the list, controlled inputs, and optional persistence.

### Context (The "Why")

Real apps combine these concepts. A todo list is a classic example that shows how to add items, toggle completion, and optionally sync with storage.

=== "The Code"

    ```tsx
    // src/TodoApp.tsx
    import React, { useState, useEffect } from 'react';

    type Todo = {
      id: number;
      text: string;
      done: boolean;
    };

    function TodoItem({ todo, onToggle, onRemove }: {
      todo: Todo;
      onToggle: (id: number) => void;
      onRemove: (id: number) => void;
    }) {
      return (
        <li>
          <input
            type="checkbox"
            checked={todo.done}
            onChange={() => onToggle(todo.id)}
          />
          <span style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>
            {todo.text}
          </span>
          <button onClick={() => onRemove(todo.id)}>Remove</button>
        </li>
      );
    }

    function TodoApp() {
      const [todos, setTodos] = useState<Todo[]>([]);
      const [input, setInput] = useState('');

      useEffect(() => {
        const saved = localStorage.getItem('todos');
        if (saved) setTodos(JSON.parse(saved));
      }, []);

      useEffect(() => {
        localStorage.setItem('todos', JSON.stringify(todos));
      }, [todos]);

      const addTodo = () => {
        if (!input.trim()) return;
        setTodos((prev) => [
          ...prev,
          { id: Date.now(), text: input.trim(), done: false } satisfies Todo,
        ]);
        setInput('');
      };

      const toggleTodo = (id: number) => {
        setTodos((prev) =>
          prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
        );
      };

      const removeTodo = (id: number) => {
        setTodos((prev) => prev.filter((t) => t.id !== id));
      };

      return (
        <div>
          <h2>Todo List</h2>
          <input
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyDown={(e) => e.key === 'Enter' && addTodo()}
            placeholder="Add todo"
          />
          <button onClick={addTodo}>Add</button>
          <ul>
            {todos.map((todo) => (
              <TodoItem
                key={todo.id}
                todo={todo}
                onToggle={toggleTodo}
                onRemove={removeTodo}
              />
            ))}
          </ul>
        </div>
      );
    }

    export default TodoApp;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`TodoItem`** — Child component receives `todo`, `onToggle`, and `onRemove` as props. Callbacks keep logic in the parent.
    - **`useState<Todo[]>([])`** — Typed state. Initial value is an empty array.
    - **`useEffect` for load** — Reads from `localStorage` on mount. Runs once due to `[]`.
    - **`useEffect` for save** — Writes to `localStorage` whenever `todos` changes. Dependency `[todos]` ensures sync.
    - **`setTodos((prev) => [...])`** — Immutable updates. Never mutate `todos` directly.
    - **`key={todo.id}`** — React uses `key` to track list items. Required for dynamic lists.

---

## Running the Examples

Create a new Vite + React project:

```bash
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app
npm install
```

Replace `src/App.tsx` with any example above. Run:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Components | Functions that return JSX; compose to build UIs |
| Props | Read-only inputs from parent; customize child behavior |
| State | `useState` for mutable data; setter triggers re-render |
| useEffect | Side effects after render; cleanup on unmount or deps change |
| Lists | Use `key` for dynamic lists; immutable updates with spread |

React fundamentals—components, props, state, and hooks—form the foundation for building interactive UIs. Master these before moving to advanced patterns.
