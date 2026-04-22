# React Advanced

Beyond fundamentals, React offers patterns for sharing data across the tree (**Context**), managing complex state with reducers (**useReducer**), encapsulating logic in **custom hooks**, and optimizing performance with **memoization** and **lazy loading**.

## Overview

As apps grow, prop drilling becomes painful, state logic gets complex, and re-renders can slow the UI. Context provides a way to pass data without threading props through every level. `useReducer` handles state transitions in a predictable way. Custom hooks extract reusable logic. `React.memo`, `useMemo`, and `useCallback` reduce unnecessary work.

## What You Will Learn

- **Context** — Sharing data across the component tree
- **useReducer** — Complex state with actions and reducers
- **Custom hooks** — Reusable stateful logic
- **Performance** — `React.memo`, `useMemo`, `useCallback`, `lazy` and `Suspense`

## Prerequisites

You should understand React fundamentals: components, props, state, and `useEffect`. Familiarity with TypeScript is helpful.

---

## Context

### Concept (The "What")

**Context** lets you pass data through the component tree without prop drilling. You create a context, provide a value at a parent, and consume it in any descendant with `useContext`.

### Context (The "Why")

When many components need the same data (theme, user, locale), passing it through every intermediate component is tedious and brittle. Context provides a "broadcast" mechanism.

=== "The Code"

    ```tsx
    // src/ThemeContext.tsx
    import React, { createContext, useContext, useState } from 'react';

    type Theme = 'light' | 'dark';

    const ThemeContext = createContext<{
      theme: Theme;
      toggle: () => void;
    } | null>(null);

    export function ThemeProvider({ children }: { children: React.ReactNode }) {
      const [theme, setTheme] = useState<Theme>('light');
      const toggle = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'));
      return (
        <ThemeContext.Provider value={{ theme, toggle }}>
          {children}
        </ThemeContext.Provider>
      );
    }

    export function useTheme() {
      const ctx = useContext(ThemeContext);
      if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
      return ctx;
    }

    // src/App.tsx
    function ThemedButton() {
      const { theme, toggle } = useTheme();
      return (
        <button onClick={toggle} style={{ background: theme === 'dark' ? '#333' : '#fff' }}>
          Current: {theme}
        </button>
      );
    }

    function App() {
      return (
        <ThemeProvider>
          <ThemedButton />
        </ThemeProvider>
      );
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`createContext<T>(null)`** — Creates a context. The default value is `null`; consumers get it if used outside a Provider.
    - **`ThemeContext.Provider value={...}`** — Provides the value to all descendants. When `value` changes, consumers re-render.
    - **`useContext(ThemeContext)`** — Reads the nearest Provider's value. Returns `null` if no Provider.
    - **`useTheme()`** — Custom hook that wraps `useContext` and throws if used outside the provider. Encapsulates the contract.

---

## useReducer

### Concept (The "What")

**useReducer** manages state with a reducer function: `(state, action) => newState`. You dispatch actions, and the reducer computes the next state. Ideal for state with multiple sub-values or complex update logic.

### Context (The "Why")

When `useState` leads to many `setState` calls or interdependent updates, a reducer centralizes logic. Actions describe *what happened*; the reducer decides *how state changes*.

=== "The Code"

    ```tsx
    // src/CounterReducer.tsx
    import React, { useReducer } from 'react';

    type State = { count: number };
    type Action = { type: 'increment' } | { type: 'decrement' } | { type: 'reset' };

    function reducer(state: State, action: Action): State {
      switch (action.type) {
        case 'increment': return { count: state.count + 1 };
        case 'decrement': return { count: state.count - 1 };
        case 'reset': return { count: 0 };
        default: return state;
      }
    }

    function Counter() {
      const [state, dispatch] = useReducer(reducer, { count: 0 });

      return (
        <div>
          <p>Count: {state.count}</p>
          <button onClick={() => dispatch({ type: 'increment' })}>+</button>
          <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
          <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
        </div>
      );
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`reducer(state, action)`** — Pure function. Given current state and an action, returns new state. No side effects.
    - **`useReducer(reducer, initialState)`** — Returns `[state, dispatch]`. `dispatch(action)` calls the reducer and updates state.
    - **`Action` type** — Discriminated union. Each action has a `type`; the reducer switches on it.
    - **`dispatch({ type: 'increment' })`** — Dispatching triggers a re-render with the new state.

---

## Custom Hooks

### Concept (The "What")

A **custom hook** is a function whose name starts with `use` and that calls other hooks. It encapsulates stateful logic so multiple components can reuse it.

### Context (The "Why")

Repeated logic (form handling, API fetching, debouncing) belongs in a hook. Components stay focused on rendering; hooks handle the "how."

=== "The Code"

    ```tsx
    // src/useLocalStorage.ts
    import { useState, useEffect, useCallback } from 'react';

    export function useLocalStorage<T>(key: string, initial: T) {
      const [value, setValue] = useState<T>(() => {
        try {
          const item = localStorage.getItem(key);
          return item ? (JSON.parse(item) as T) : initial;
        } catch {
          return initial;
        }
      });

      const setStored = useCallback((v: T | ((prev: T) => T)) => {
        setValue((prev) => {
          const next = typeof v === 'function' ? (v as (p: T) => T)(prev) : v;
          localStorage.setItem(key, JSON.stringify(next));
          return next;
        });
      }, [key]);

      return [value, setStored] as const;
    }

    // Usage
    function Settings() {
      const [theme, setTheme] = useLocalStorage('theme', 'light');
      return (
        <select value={theme} onChange={(e) => setTheme(e.target.value)}>
          <option value="light">Light</option>
          <option value="dark">Dark</option>
        </select>
      );
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`useLocalStorage<T>`** — Generic hook. `T` is the type of the stored value.
    - **Lazy initial state** — `useState(() => ...)` runs once. Avoids reading `localStorage` on every render.
    - **`useCallback`** — Memoizes the setter so it doesn't change on every render. Dependency `[key]` ensures correctness if key changes.
    - **`as const`** — Returns `[T, (v) => void]` tuple for better inference.

---

## Performance Optimization

### Concept (The "What")

React re-renders when state or props change. **Memoization** skips re-renders or recomputation when inputs haven't changed. `React.memo` wraps components; `useMemo` caches values; `useCallback` caches functions. `lazy` and `Suspense` defer loading heavy components.

### Context (The "Why")

Unnecessary re-renders and repeated calculations can slow large apps. Memoization trades a small amount of memory for faster renders. Code splitting reduces initial bundle size.

=== "The Code"

    ```tsx
    // src/OptimizedList.tsx
    import React, { memo, useMemo, useCallback, lazy, Suspense } from 'react';

    const HeavyChart = lazy(() => import('./HeavyChart'));

    type Item = { id: number; name: string };

    const ItemRow = memo(function ItemRow({ item, onSelect }: {
      item: Item;
      onSelect: (id: number) => void;
    }) {
      return (
        <tr onClick={() => onSelect(item.id)}>
          <td>{item.id}</td>
          <td>{item.name}</td>
        </tr>
      );
    });

    function ItemList({ items }: { items: Item[] }) {
      const onSelect = useCallback((id: number) => {
        console.log('Selected', id);
      }, []);

      const sortedItems = useMemo(
        () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
        [items]
      );

      return (
        <div>
          <table>
            {sortedItems.map((item) => (
              <ItemRow key={item.id} item={item} onSelect={onSelect} />
            ))}
          </table>
          <Suspense fallback={<p>Loading chart...</p>}>
            <HeavyChart />
          </Suspense>
        </div>
      );
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`memo(ItemRow)`** — Re-renders only when `item` or `onSelect` change. Shallow comparison. Use when parent re-renders often but props are stable.
    - **`useCallback(fn, deps)`** — Returns a stable function reference. Prevents `ItemRow` from re-rendering when parent passes a new `onSelect` each render.
    - **`useMemo(() => ..., [items])`** — Caches the sorted array. Recomputes only when `items` changes.
    - **`lazy(() => import(...))`** — Defers loading the module until the component is rendered. Reduces initial bundle.
    - **`Suspense`** — Shows `fallback` while the lazy component loads. Required when using `lazy`.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Context | Share data without prop drilling; Provider + useContext |
| useReducer | Complex state with actions; reducer is pure |
| Custom hooks | Encapsulate logic; name starts with `use` |
| memo | Skip re-render when props are unchanged |
| useMemo | Cache expensive computations |
| useCallback | Stable function references for child props |
| lazy + Suspense | Code-split and defer heavy components |

Advanced React patterns—Context, useReducer, custom hooks, and memoization—help you build scalable, performant applications.
