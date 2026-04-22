# Vue Fundamentals

Vue is a progressive framework for building user interfaces. It uses **components**—reusable pieces of UI—with **reactive data** that automatically updates the DOM when it changes. **Computed properties** derive values from reactive state, and **lifecycle hooks** let you run code at specific stages of a component's life.

## Overview

Vue components are defined with a template (HTML-like syntax), script (logic), and optional styles. The Options API uses `data()`, `computed`, and `methods`. Vue's reactivity system tracks dependencies and updates the DOM efficiently when data changes.

## What You Will Learn

- **Components** — Single-file components, template syntax, and composition
- **Reactive data** — `data()`, `ref`, reactive state
- **Computed properties** — Derived values that cache and update automatically
- **Lifecycle** — `mounted`, `updated`, `unmounted`, and lifecycle hooks
- A complete runnable counter and todo app

## Prerequisites

You should understand JavaScript (functions, arrays, objects) and basic HTML. Familiarity with npm and a terminal is assumed.

---

## Components

!!! note "TypeScript in Vue SFCs"
    Use `<script lang="ts">` to enable TypeScript in single-file components. Combine with `defineComponent` for proper type inference in the Options API.

### Concept (The "What")

A **Vue component** is a self-contained unit with template, script, and style. It can be a single file (`.vue`) or defined inline. Components are registered and used like custom HTML elements.

### Context (The "Why")

Components encapsulate structure, logic, and styling. They're reusable and composable. Vue's single-file components (SFC) keep everything for one component in one place.

=== "The Code"

    ```vue
    <!-- src/components/Greeting.vue -->
    <template>
      <h1>Hello, Vue!</h1>
    </template>

    <script lang="ts">
    import { defineComponent } from 'vue'

    export default defineComponent({
      name: 'Greeting'
    })
    </script>
    ```

    ```vue
    <!-- src/App.vue -->
    <template>
      <div>
        <Greeting />
        <button>Click me</button>
      </div>
    </template>

    <script lang="ts">
    import { defineComponent } from 'vue'
    import Greeting from './components/Greeting.vue'

    export default defineComponent({
      name: 'App',
      components: { Greeting }
    })
    </script>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`<template>`** — HTML-like markup. Vue compiles it to a render function.

    - **`export default`** — Component options object. `name` helps with debugging.

    - **`<Greeting />`** — Use components like HTML tags. PascalCase or kebab-case (`<greeting />`).

    - **`components: { Greeting }`** — Register components for use in the template. Local registration.

---

## Reactive Data

!!! abstract "Reactivity is Automatic"
    Vue's reactivity system tracks which properties are used in templates and computed properties. When reactive data changes, only the affected parts of the DOM update—no manual diffing required.

### Concept (The "What")

**Reactive data** is state that Vue tracks. When it changes, the DOM updates automatically. In the Options API, `data()` returns an object; Vue makes its properties reactive.

### Context (The "Why")

Without reactivity, you'd manually update the DOM when data changes. Vue's reactivity system tracks which properties are used and re-renders only what's needed.

=== "The Code"

    ```vue
    <!-- src/Counter.vue -->
    <template>
      <div>
        <p>Count: {{ count }}</p>
        <button @click="increment">Increment</button>
        <button @click="decrement">Decrement</button>
      </div>
    </template>

    <script>
    export default {
      name: 'Counter',
      data() {
        return {
          count: 0
        }
      },
      methods: {
        increment() {
          this.count++
        },
        decrement() {
          this.count--
        }
      }
    }
    </script>
    ```

=== "The Explanation"

    - **`data()`** — Must be a function returning an object. Each instance gets its own copy. Vue makes properties reactive.

    - **`{{ count }}`** — Mustache syntax. Interpolates the value. Updates when `count` changes.

    - **`@click`** — Shorthand for `v-on:click`. Binds to a method.

    - **`this.count++`** — Mutating reactive data triggers updates. Vue's reactivity system detects the change.

---

## Computed Properties

!!! ts57 "satisfies for Array Validation"
    The `satisfies` operator in TypeScript 5.7+ validates that `items` matches `Item[]` without widening the array type. Use it when you want compile-time validation of object shapes.

### Concept (The "What")

**Computed properties** are derived values that cache their result. They only recompute when their dependencies change. Use them for filtered lists, formatted strings, or expensive calculations.

### Context (The "Why")

Putting logic in the template makes it hard to read and can cause repeated computation. Computed properties centralize logic and cache results. They're more efficient than methods for derived data.

=== "The Code"

    ```vue
    <!-- src/SearchList.vue -->
    <template>
      <div>
        <input v-model="search" placeholder="Search" />
        <ul>
          <li v-for="item in filteredItems" :key="item.id">
            {{ item.name }}
          </li>
        </ul>
      </div>
    </template>

    <script lang="ts">
    import { defineComponent } from 'vue'

    interface Item {
      id: number
      name: string
    }

    export default defineComponent({
      name: 'SearchList',
      data() {
        return {
          search: '',
          items: [
            { id: 1, name: 'Apple' },
            { id: 2, name: 'Banana' },
            { id: 3, name: 'Cherry' }
          ] satisfies Item[]
        }
      },
      computed: {
        filteredItems(): Item[] {
          const q = this.search.toLowerCase()
          return this.items.filter(item =>
            item.name.toLowerCase().includes(q)
          )
        }
      }
    })
    </script>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`computed: { filteredItems() { ... } }`** — Computed property. Cached until `search` or `items` change.

    - **`v-model="search"`** — Two-way binding. Updates `search` on input; input reflects `search`.

    - **`v-for="item in filteredItems"`** — Renders a list. Use `:key` for stable identity.

    - **`filteredItems`** — Used like data. No parentheses when calling. Vue tracks dependencies automatically.

---

## Lifecycle Hooks

### Concept (The "What")

**Lifecycle hooks** are functions that run at specific stages: creation, mounting, updating, unmounting. Use them to fetch data, set up subscriptions, or clean up.

### Context (The "Why")

Components need to run code at specific times: fetch data when mounted, clean up when unmounted. Lifecycle hooks provide those entry points.

| Hook | When |
|------|------|
| `beforeCreate` | Before instance init |
| `created` | After instance ready, before mount |
| `beforeMount` | Before DOM mount |
| `mounted` | After DOM mounted |
| `beforeUpdate` | Before re-render |
| `updated` | After re-render |
| `beforeUnmount` | Before unmount |
| `unmounted` | After unmount |

=== "The Code"

    ```vue
    <!-- src/Timer.vue -->
    <template>
      <p>Elapsed: {{ seconds }} seconds</p>
    </template>

    <script>
    export default {
      name: 'Timer',
      data() {
        return { seconds: 0 }
      },
      mounted() {
        this.intervalId = setInterval(() => {
          this.seconds++
        }, 1000)
      },
      unmounted() {
        clearInterval(this.intervalId)
      }
    }
    </script>
    ```

=== "The Explanation"

    - **`mounted()`** — Runs after the component is in the DOM. Use for DOM access, timers, subscriptions.

    - **`unmounted()`** — Runs when the component is removed. Clean up timers, listeners, subscriptions.

    - **`this.intervalId`** — Storing the interval ID on the instance. Clean up in `unmounted` prevents memory leaks.

---

## Complete Example: Todo List

!!! ts57 "satisfies for Object Validation"
    When adding a new todo, `{ id, text, done } satisfies Todo` validates the object shape at compile time. The `satisfies` operator ensures type safety without widening the inferred type.

### Concept (The "What")

A todo list combines reactive data, computed properties, lifecycle hooks, and persistence. It demonstrates a realistic pattern: local state, filtered views, and optional localStorage sync.

### Context (The "Why")

Real apps combine these concepts. A todo list shows how to add items, toggle completion, filter, and persist.

=== "The Code"

    ```vue
    <!-- src/TodoApp.vue -->
    <template>
      <div>
        <h2>Todo List</h2>
        <input
          v-model="input"
          placeholder="Add todo"
          @keydown.enter="addTodo"
        />
        <button @click="addTodo">Add</button>
        <ul>
          <li v-for="todo in filteredTodos" :key="todo.id">
            <input
              type="checkbox"
              :checked="todo.done"
              @change="toggleTodo(todo.id)"
            />
            <span :style="{ textDecoration: todo.done ? 'line-through' : 'none' }">
              {{ todo.text }}
            </span>
            <button @click="removeTodo(todo.id)">Remove</button>
          </li>
        </ul>
        <p v-if="todos.length">
          {{ remaining }} of {{ todos.length }} remaining
        </p>
      </div>
    </template>

    <script>
    export default {
      name: 'TodoApp',
      data() {
        return {
          todos: [],
          input: '',
          filter: 'all'
        }
      },
      computed: {
        filteredTodos() {
          if (this.filter === 'active') return this.todos.filter(t => !t.done)
          if (this.filter === 'done') return this.todos.filter(t => t.done)
          return this.todos
        },
        remaining() {
          return this.todos.filter(t => !t.done).length
        }
      },
      mounted() {
        const saved = localStorage.getItem('todos')
        if (saved) this.todos = JSON.parse(saved)
      },
      updated() {
        localStorage.setItem('todos', JSON.stringify(this.todos))
      },
      methods: {
        addTodo() {
          if (!this.input.trim()) return
          this.todos.push({
            id: Date.now(),
            text: this.input.trim(),
            done: false
          })
          this.input = ''
        },
        toggleTodo(id) {
          const t = this.todos.find(t => t.id === id)
          if (t) t.done = !t.done
        },
        removeTodo(id) {
          this.todos = this.todos.filter(t => t.id !== id)
        }
      }
    }
    </script>
    ```

=== "The Explanation"

    - **`filteredTodos`** — Computed property. Filters by `filter` state. Recomputes when `todos` or `filter` change.

    - **`remaining`** — Another computed. Counts incomplete todos.

    - **`mounted()`** — Load from localStorage on first render.

    - **`updated()`** — Save to localStorage after any change. Simpler than watching; runs after every update.

    - **`@keydown.enter`** — Modifier. Only fires when Enter is pressed.

---

## Running the Examples

Create a new Vite + Vue project with TypeScript:

```bash
npm create vite@latest my-vue-app -- --template vue-ts
cd my-vue-app
npm install
```

Replace `src/App.vue` or add components as shown. Run:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| Components | SFC with template, script, style; register and compose |
| Reactive data | `data()` returns object; Vue tracks and updates DOM |
| Computed | Derived values; cached; recompute when deps change |
| Lifecycle | `mounted`, `unmounted` for setup and cleanup |
| v-model | Two-way binding for form inputs |
| v-for | List rendering; use `:key` for stable identity |

Vue fundamentals—components, reactive data, computed properties, and lifecycle—form the foundation for building reactive UIs. This chapter uses TypeScript throughout; master these before moving to the Composition API.
