# State Management

As applications grow, state spreads across many components. **State management libraries** centralize state, provide predictable updates, and integrate with TypeScript for type-safe stores. This chapter covers Redux Toolkit (React), Zustand (React), and Pinia (Vue).

## Overview

State management solves three problems: **shared state** across components, **predictable updates** via actions, and **devtools** for debugging. Redux Toolkit simplifies Redux with slices and Immer. Zustand offers a minimal API. Pinia is Vue's official store—simple, typed, and composable.

## What You Will Learn

- **Redux Toolkit** — Slices, `createSlice`, typed hooks and dispatch
- **Zustand** — Minimal store with TypeScript
- **Pinia** — Vue stores with `defineStore`, actions, getters
- **Type-safe patterns** — Shared types, inferring from slices

## Prerequisites

You should understand React or Vue fundamentals and TypeScript basics. Familiarity with state and props is assumed.

---

## Redux Toolkit (React)

!!! ts57 "satisfies for Initial State"
    Use `satisfies` to validate that `initialState` matches `CounterState` without widening. TypeScript 5.7+ ensures the shape is correct while preserving literal inference.

!!! note "Redux Toolkit vs Plain Redux"
    Redux Toolkit reduces boilerplate with `createSlice` (auto-generated actions), Immer (mutating drafts), and built-in devtools. For new projects, prefer RTK over plain Redux.

### Concept (The "What")

**Redux Toolkit** (RTK) is the official Redux package. It provides `createSlice` to define reducers and actions in one place, `configureStore` for the store, and `useAppDispatch` / `useAppSelector` for typed hooks.

### Context (The "Why")

Plain Redux is verbose. RTK reduces boilerplate with Immer (mutating drafts), auto-generated actions, and built-in devtools. TypeScript inference works well with slices.

=== "The Code"

    ```ts
    // src/store/counterSlice.ts
    import { createSlice, PayloadAction } from '@reduxjs/toolkit'

    interface CounterState {
      value: number
    }

    const initialState = { value: 0 } satisfies CounterState

    const counterSlice = createSlice({
      name: 'counter',
      initialState,
      reducers: {
        increment: (state) => {
          state.value += 1
        },
        decrement: (state) => {
          state.value -= 1
        },
        incrementByAmount: (state, action: PayloadAction<number>) => {
          state.value += action.payload
        }
      }
    })

    export const { increment, decrement, incrementByAmount } = counterSlice.actions
    export default counterSlice.reducer
    ```

    ```ts
    // src/store/index.ts
    import { configureStore } from '@reduxjs/toolkit'
    import counterReducer from './counterSlice'

    export const store = configureStore({
      reducer: {
        counter: counterReducer
      }
    })

    export type RootState = ReturnType<typeof store.getState>
    export type AppDispatch = typeof store.dispatch
    ```

    ```ts
    // src/hooks.ts
    import { useDispatch, useSelector } from 'react-redux'
    import type { RootState, AppDispatch } from './store'

    export const useAppDispatch = useDispatch.withTypes<AppDispatch>()
    export const useAppSelector = useSelector.withTypes<RootState>()
    ```

    ```tsx
    // src/Counter.tsx
    import { useAppSelector, useAppDispatch } from './hooks'
    import { increment, decrement } from './store/counterSlice'

    function Counter() {
      const count = useAppSelector((state) => state.counter.value)
      const dispatch = useAppDispatch()

      return (
        <div>
          <p>Count: {count}</p>
          <button onClick={() => dispatch(increment())}>+</button>
          <button onClick={() => dispatch(decrement())}>-</button>
        </div>
      )
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`createSlice`** — Defines `name`, `initialState`, and `reducers`. Uses Immer: you can "mutate" `state`; it produces correct immutability.

    - **`PayloadAction<number>`** — Types the action payload. `incrementByAmount` receives a number.

    - **`RootState`** — Inferred from `store.getState()`. Used for typed `useSelector`.

    - **`useAppDispatch` / `useAppSelector`** — Typed hooks. `dispatch` knows action types; selector receives `RootState`.

---

## Zustand (React)

!!! abstract "When to Choose Zustand"
    Zustand is ideal for small to medium apps or when you want a lightweight store without Redux's ceremony. No provider, no actions/reducers—just `create` and a hook.

### Concept (The "What")

**Zustand** is a minimal state library. You create a store with `create` and a function that returns state and actions. No providers, no reducers—just a hook. TypeScript inference is straightforward.

### Context (The "Why")

Zustand is simpler than Redux. No boilerplate, no actions/reducers split. Good for small to medium apps or when you want a lightweight store.

=== "The Code"

    ```ts
    // src/store/useCounterStore.ts
    import { create } from 'zustand'

    interface CounterState {
      count: number
      increment: () => void
      decrement: () => void
      reset: () => void
    }

    export const useCounterStore = create<CounterState>((set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 })),
      decrement: () => set((state) => ({ count: state.count - 1 })),
      reset: () => set({ count: 0 })
    }))
    ```

    ```ts
    // src/store/useTodoStore.ts
    import { create } from 'zustand'

    interface Todo {
      id: number
      text: string
      done: boolean
    }

    interface TodoState {
      todos: Todo[]
      addTodo: (text: string) => void
      toggleTodo: (id: number) => void
      removeTodo: (id: number) => void
    }

    export const useTodoStore = create<TodoState>((set) => ({
      todos: [],
      addTodo: (text) =>
        set((state) => ({
          todos: [...state.todos, { id: Date.now(), text, done: false }]
        })),
      toggleTodo: (id) =>
        set((state) => ({
          todos: state.todos.map((t) =>
            t.id === id ? { ...t, done: !t.done } : t
          )
        })),
      removeTodo: (id) =>
        set((state) => ({
          todos: state.todos.filter((t) => t.id !== id)
        }))
    }))
    ```

    ```tsx
    // src/Counter.tsx
    import { useCounterStore } from './store/useCounterStore'

    function Counter() {
      const { count, increment, decrement } = useCounterStore()

      return (
        <div>
          <p>Count: {count}</p>
          <button onClick={increment}>+</button>
          <button onClick={decrement}>-</button>
        </div>
      )
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`create<CounterState>((set) => ({ ... }))`** — Generic types the store. `set` updates state. `set` can take a function for derived updates.

    - **`set((state) => ({ count: state.count + 1 }))`** — Functional update. Receives current state; returns partial update.

    - **`useCounterStore()`** — Hook returns the whole store. For performance, use selectors: `useCounterStore((s) => s.count)`.

    - **No provider** — Zustand stores are global. No need to wrap the app.

---

## Pinia (Vue)

!!! ts57 "Pinia Replaces Vuex"
    Vuex is being phased out. Pinia is simpler, has better TypeScript support, and works seamlessly with the Composition API. No mutations—only actions.

### Concept (The "What")

**Pinia** is Vue's official store. You define a store with `defineStore` and an options object. `state`, `getters`, and `actions` are typed. Use in components with `useStore()`.

### Context (The "Why")

Vuex is being phased out. Pinia is simpler, has better TypeScript support, and works with the Composition API. No mutations—only actions. Modular by design.

=== "The Code"

    ```ts
    // src/stores/counter.ts
    import { defineStore } from 'pinia'

    export const useCounterStore = defineStore('counter', {
      state: () => ({
        count: 0
      }),
      getters: {
        doubled: (state) => state.count * 2
      },
      actions: {
        increment() {
          this.count++
        },
        decrement() {
          this.count--
        }
      }
    })
    ```

    ```ts
    // src/stores/todos.ts
    import { defineStore } from 'pinia'

    interface Todo {
      id: number
      text: string
      done: boolean
    }

    export const useTodoStore = defineStore('todos', {
      state: () => ({
        todos: [] as Todo[]
      }),
      getters: {
        remaining: (state) => state.todos.filter((t) => !t.done).length
      },
      actions: {
        addTodo(text: string) {
          this.todos.push({ id: Date.now(), text, done: false })
        },
        toggleTodo(id: number) {
          const t = this.todos.find((t) => t.id === id)
          if (t) t.done = !t.done
        },
        removeTodo(id: number) {
          this.todos = this.todos.filter((t) => t.id !== id)
        }
      }
    })
    ```

    ```vue
    <!-- src/App.vue -->
    <template>
      <div>
        <p>Count: {{ counterStore.count }}</p>
        <p>Doubled: {{ counterStore.doubled }}</p>
        <button @click="counterStore.increment">+</button>
        <button @click="counterStore.decrement">-</button>
      </div>
    </template>

    <script setup lang="ts">
    import { useCounterStore } from './stores/counter'

    const counterStore = useCounterStore()
    </script>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`defineStore('counter', { ... })`** — First arg is the store id. Options: `state`, `getters`, `actions`.

    - **`state: () => ({ ... })`** — Factory function. Each app instance gets its own state (important for SSR).

    - **`getters`** — Computed from state. `doubled` is inferred as `number`.

    - **`actions`** — `this` refers to the store. Mutate `this.count` directly; Pinia tracks it.

    - **`useCounterStore()`** — Returns the store instance. Use in `setup` or Composition API.

---

## Composition API Style Store (Pinia)

### Concept (The "What")

Pinia also supports a **setup-style** store definition. You use `ref`, `computed`, and functions—similar to the Composition API. Good for complex stores or when you prefer that style.

### Context (The "Why")

Some developers prefer the Composition API style. Setup stores are more flexible and can compose logic easily.

=== "The Code"

    ```ts
    // src/stores/counterSetup.ts
    import { defineStore } from 'pinia'
    import { ref, computed } from 'vue'

    export const useCounterStore = defineStore('counter', () => {
      const count = ref(0)
      const doubled = computed(() => count.value * 2)

      function increment() {
        count.value++
      }

      function decrement() {
        count.value--
      }

      return { count, doubled, increment, decrement }
    })
    ```

=== "The Explanation"

    - **`defineStore('counter', () => { ... })`** — Second arg is a setup function. Like `setup()` in a component.

    - **`ref`, `computed`** — Vue reactivity. Return what you want to expose.

    - **Return object** — All returned properties become store state, getters, or actions. Fully typed.

---

## Running the Examples

Create a new Vite project with React or Vue:

```bash
# React
npm create vite@latest my-app -- --template react-ts
# Vue
npm create vite@latest my-app -- --template vue-ts
cd my-app
npm install
```

Install the state library of your choice:

```bash
# Redux Toolkit
npm install @reduxjs/toolkit react-redux
# Zustand
npm install zustand
# Pinia
npm install pinia
```

Then add the store and wire it up as shown above. Run `npm run dev` and open `http://localhost:5173`.

---

## Summary

| Library | Use Case | Key Idea |
|---------|----------|----------|
| Redux Toolkit | Large apps, strict patterns | Slices, typed hooks, dispatch |
| Zustand | Lightweight, simple | `create`, no provider, selectors |
| Pinia | Vue apps | `defineStore`, state/getters/actions |

| Pattern | TypeScript |
|---------|------------|
| Redux | `RootState`, `AppDispatch`, `PayloadAction` |
| Zustand | `create<State>((set) => ...)` |
| Pinia | `state: () => ({ ... })`, inferred getters/actions |

State management with TypeScript—Redux Toolkit, Zustand, and Pinia—gives you predictable updates and type-safe stores across React and Vue.
