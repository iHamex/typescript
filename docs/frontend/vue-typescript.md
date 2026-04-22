# Vue with TypeScript

TypeScript brings type safety to Vue: typed props, typed events, and typed Composition API. This chapter covers `defineComponent`, `PropType`, the Composition API with TypeScript, and refs and reactive state with proper typing.

## Overview

Vue 3 supports TypeScript natively. You can use the Options API with `defineComponent` for better inference, or the Composition API with `ref`, `reactive`, and `computed`—all fully typed. Props and emits are typed for clarity and safety.

## What You Will Learn

- **defineComponent** — Component definition with type inference
- **PropType** — Typing props with runtime validation
- **Composition API** — `ref`, `reactive`, `computed` with TypeScript
- **Typing emits** — Event payloads and validation
- **provide/inject** — Typed dependency injection

## Prerequisites

You should understand Vue fundamentals and TypeScript basics (interfaces, generics). Familiarity with the Composition API is helpful.

---

## defineComponent

### Concept (The "What")

**defineComponent** is a helper that returns the component options object with improved TypeScript inference. It enables type checking for `data`, `computed`, `methods`, and `props` in the Options API.

### Context (The "Why")

Without `defineComponent`, TypeScript can't infer `this` in methods. `defineComponent` gives you proper typing for `this.data`, `this.computed`, and `this.methods`.

=== "The Code"

    ```vue
    <!-- src/Card.vue -->
    <template>
      <div class="card">
        <h2>{{ title }}</h2>
        <p v-if="subtitle">{{ subtitle }}</p>
        <slot />
      </div>
    </template>

    <script lang="ts">
    import { defineComponent } from 'vue'

    export default defineComponent({
      name: 'Card',
      props: {
        title: {
          type: String,
          required: true
        },
        subtitle: {
          type: String,
          default: ''
        }
      },
      methods: {
        getTitle(): string {
          return this.title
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

    - **`defineComponent({ ... })`** — Wraps the options object. TypeScript infers `this.title` and `this.subtitle` from props.

    - **`<script lang="ts">`** — Use TypeScript in the script block.

    - **`props`** — Object with type and validator. `this.title` is typed as `string`.

    - **`getTitle(): string`** — TypeScript knows `this` has `title` and `subtitle`.

---

## PropType

!!! abstract "PropType vs Type-Only Props"
    For simple props, Vue's built-in types suffice. Use `PropType` when you need runtime validation for objects, arrays, or custom constructors—it bridges Vue's runtime prop system with TypeScript's static types.

### Concept (The "What")

**PropType** is a type for validating props at runtime. For complex types (objects, arrays, custom classes), use `PropType` to ensure the prop matches the expected shape.

### Context (The "Why")

String and Number props are simple. For objects or arrays, you need `PropType` so Vue validates correctly and TypeScript infers the type.

=== "The Code"

    ```vue
    <!-- src/UserCard.vue -->
    <template>
      <div>
        <h3>{{ user.name }}</h3>
        <p>{{ user.email }}</p>
      </div>
    </template>

    <script lang="ts">
    import { defineComponent, PropType } from 'vue'

    interface User {
      id: string
      name: string
      email: string
    }

    export default defineComponent({
      name: 'UserCard',
      props: {
        user: {
          type: Object as PropType<User>,
          required: true
        },
        tags: {
          type: Array as PropType<string[]>,
          default: () => []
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

    - **`Object as PropType<User>`** — Tells Vue to treat the prop as an object and TypeScript to infer `User`. Runtime validation still checks it's an object.

    - **`Array as PropType<string[]>`** — Array of strings. `default: () => []` returns a new array per instance.

    - **`PropType<T>`** — Generic. Use with `Object`, `Array`, `Function`, or custom constructors.

---

## Composition API with TypeScript

### Concept (The "What")

The **Composition API** uses `ref`, `reactive`, and `computed` instead of `data()` and `computed`. With TypeScript, you type the generic: `ref<string>`, `ref<User | null>`, `reactive<State>`.

### Context (The "Why")

The Composition API is more flexible for logic reuse. TypeScript inference works well: `ref(0)` infers `Ref<number>`; `ref<User | null>(null)` needs an explicit type for complex shapes.

=== "The Code"

    ```vue
    <!-- src/Counter.vue -->
    <template>
      <div>
        <p>Count: {{ count }}</p>
        <button @click="increment">+</button>
        <button @click="decrement">-</button>
      </div>
    </template>

    <script setup lang="ts">
    import { ref, computed } from 'vue'

    const count = ref(0)
    const doubled = computed(() => count.value * 2)

    function increment() {
      count.value++
    }

    function decrement() {
      count.value--
    }
    </script>
    ```

    ```vue
    <!-- With script (no setup) -->
    <script lang="ts">
    import { defineComponent, ref, computed } from 'vue'

    export default defineComponent({
      setup() {
        const count = ref(0)
        const doubled = computed(() => count.value * 2)
        return { count, doubled }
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

    - **`ref(0)`** — Inferred as `Ref<number>`. Access `.value` in script; in template, Vue unwraps refs.

    - **`computed(() => count.value * 2)`** — Returns `ComputedRef<number>`. Dependencies are tracked automatically.

    - **`<script setup>`** — Top-level bindings are exposed to template. No `return` needed.

    - **`setup()` return** — Without `setup` sugar, return an object. Its properties become available in template.

---

## Typing Emits

### Concept (The "What")

**Emits** are events a component emits to its parent. With TypeScript, you declare the event name and payload type. TypeScript validates the emitted payload when the parent listens.

### Context (The "Why")

Untyped emits lead to runtime errors. Typed emits ensure the parent receives the expected payload shape.

=== "The Code"

    ```vue
    <!-- src/Modal.vue -->
    <template>
      <div v-if="show" class="modal">
        <slot />
        <button @click="close">Close</button>
      </div>
    </template>

    <script setup lang="ts">
    import { ref } from 'vue'

    const props = defineProps<{ show: boolean }>()
    const emit = defineEmits<{
      close: []
      confirm: [value: string]
    }>()

    const close = () => emit('close')
    const confirm = (value: string) => emit('confirm', value)
    </script>
    ```

    ```vue
    <!-- Parent usage -->
    <template>
      <Modal :show="show" @close="show = false" @confirm="handleConfirm" />
    </template>

    <script setup lang="ts">
    const handleConfirm = (value: string) => {
      console.log(value)
    }
    </script>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`defineEmits<{ close: []; confirm: [value: string] }>()`** — Object syntax. `close` has no payload; `confirm` has one string.

    - **`emit('close')`** — No payload. `emit('confirm', value)` — TypeScript checks `value` is `string`.

    - **`@confirm="handleConfirm"`** — Parent receives the payload. Handler is typed as `(value: string) => void`.

---

## provide/inject with TypeScript

### Concept (The "What")

**provide** and **inject** pass data from parent to descendants without prop drilling. With TypeScript, you use a symbol or string key and type the injected value.

### Context (The "Why")

Context-like data (theme, user, config) can be provided at the root and injected anywhere. Typing ensures consumers get the right shape.

=== "The Code"

    ```ts
    // src/keys.ts
    import type { InjectionKey } from 'vue'

    export interface Theme {
      mode: 'light' | 'dark'
      toggle: () => void
    }

    export const ThemeKey: InjectionKey<Theme> = Symbol('theme')
    ```

    ```vue
    <!-- src/App.vue -->
    <script setup lang="ts">
    import { provide, ref } from 'vue'
    import { ThemeKey, type Theme } from './keys'

    const mode = ref<'light' | 'dark'>('light')
    const theme: Theme = {
      mode: mode.value,
      toggle: () => { mode.value = mode.value === 'light' ? 'dark' : 'light' }
    }
    provide(ThemeKey, theme)
    </script>
    ```

    ```vue
    <!-- src/ThemedButton.vue -->
    <script setup lang="ts">
    import { inject } from 'vue'
    import { ThemeKey } from './keys'

    const theme = inject(ThemeKey)
    if (!theme) throw new Error('Theme not provided')
    </script>

    <template>
      <button @click="theme.toggle">{{ theme.mode }}</button>
    </template>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`InjectionKey<Theme>`** — Symbol key for type-safe injection. Ensures `provide` and `inject` use the same type.

    - **`provide(ThemeKey, theme)`** — TypeScript checks `theme` matches `Theme`.

    - **`inject(ThemeKey)`** — Returns `Theme | undefined`. Check for undefined or use `inject(ThemeKey)!` if you know it's provided.

---

## Running the Examples

Create a new Vite + Vue project with TypeScript:

```bash
npm create vite@latest my-vue-app -- --template vue-ts
cd my-vue-app
npm install
```

Replace or add components in `src/` as shown above. Run:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser.

---

## Summary

| Topic | Key Idea |
|-------|----------|
| defineComponent | Type inference for Options API; `this` typed |
| PropType | `Object as PropType<User>` for complex props |
| Composition API | `ref<T>`, `reactive<T>`, `computed` with generics |
| defineEmits | Emit payload types; `{ event: [payload] }` |
| provide/inject | `InjectionKey<T>` for typed context |

Vue with TypeScript—defineComponent, PropType, Composition API, and typed emits—makes your components predictable and your editor your ally.
