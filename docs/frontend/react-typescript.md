# React with TypeScript

TypeScript brings type safety to React: typed props, typed event handlers, typed refs, and generic components. This chapter covers how to type components, events, refs, and common patterns so your React code is both correct and maintainable.

## Overview

React's JSX and component model work seamlessly with TypeScript. You type props with interfaces or inline object types, type event handlers with React's synthetic event types, and use refs with `RefObject` or `MutableRefObject`. Generic components let you build flexible, type-safe abstractions.

## What You Will Learn

- **Typing props** — Interfaces, optional props, children
- **Typing events** — `ChangeEvent`, `MouseEvent`, form handlers
- **Typing refs** — `useRef` for DOM elements and mutable values
- **Generic components** — Type-safe list and form components
- **Common patterns** — Extending HTML attributes, forwardRef

## Prerequisites

You should understand React fundamentals and TypeScript basics (interfaces, generics). Familiarity with JSX is assumed.

---

## Typing Props

!!! note "Props and Type Safety"
    Typed props catch mistakes at compile time. Use `interface` for reusable shapes and inline types for simple, one-off props.

### Concept (The "What")

Props are typed with an interface or inline object type. You can make props optional with `?`, provide defaults, and type `children` explicitly.

### Context (The "Why")

Untyped props lead to runtime errors and poor editor support. Typed props catch mistakes at compile time and enable autocomplete.

=== "The Code"

    ```tsx
    // src/Card.tsx
    import React from 'react';

    interface CardProps {
      title: string;
      subtitle?: string;
      children?: React.ReactNode;
      onAction?: () => void;
    }

    function Card({ title, subtitle, children, onAction }: CardProps) {
      return (
        <div className="card">
          <h2>{title}</h2>
          {subtitle && <p>{subtitle}</p>}
          {children}
          {onAction && <button onClick={onAction}>Action</button>}
        </div>
      );
    }

    // Usage
    <Card title="Hello" subtitle="World" onAction={() => {}}>
      <p>Content</p>
    </Card>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`interface CardProps`** — Defines the shape of props. `title` is required; `subtitle`, `children`, `onAction` are optional.
    - **`React.ReactNode`** — Type for `children`: can be elements, strings, numbers, fragments, etc.
    - **`onAction?: () => void`** — Optional callback with no args and no return. Use `void` for event handlers.
    - **Destructuring with types** — `{ title, subtitle, ... }: CardProps` keeps the component signature clean.

---

## Typing Events

### Concept (The "What")

React uses synthetic events. Types like `ChangeEvent<HTMLInputElement>` and `MouseEvent<HTMLButtonElement>` come from `@types/react`. The generic parameter is the element type.

### Context (The "Why")

Event handlers receive an event object. Typing it gives you correct `target`, `currentTarget`, and `preventDefault`. Form events need the right element type for `target.value`.

=== "The Code"

    ```tsx
    // src/FormExample.tsx
    import React, { useState, ChangeEvent, FormEvent, MouseEvent } from 'react';

    function FormExample() {
      const [name, setName] = useState('');
      const [email, setEmail] = useState('');

      const handleNameChange = (e: ChangeEvent<HTMLInputElement>) => {
        setName(e.target.value);
      };

      const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
        e.preventDefault();
        console.log({ name, email });
      };

      const handleClick = (e: MouseEvent<HTMLButtonElement>) => {
        e.stopPropagation();
      };

      return (
        <form onSubmit={handleSubmit}>
          <input value={name} onChange={handleNameChange} />
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
          />
          <button type="submit" onClick={handleClick}>Submit</button>
        </form>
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

    - **`ChangeEvent<HTMLInputElement>`** — For `onChange`. `e.target` is typed as `HTMLInputElement`, so `e.target.value` is `string`.
    - **`FormEvent<HTMLFormElement>`** — For `onSubmit`. Use `e.preventDefault()` to avoid page reload.
    - **`MouseEvent<HTMLButtonElement>`** — For `onClick`. Generic matches the element.
    - **Inline handlers** — `(e) => setEmail(e.target.value)` infers the event type from context.

---

## Typing Refs

### Concept (The "What")

**Refs** hold a reference to a DOM element or a mutable value. `useRef<HTMLInputElement>(null)` returns `RefObject<HTMLInputElement>`. For mutable values, `useRef<T>(initial)` returns `MutableRefObject<T>`.

### Context (The "Why")

Refs let you focus inputs, measure elements, or integrate with third-party DOM libraries. Typing refs ensures you call the right methods on the right elements.

=== "The Code"

    ```tsx
    // src/RefExample.tsx
    import React, { useRef, useEffect } from 'react';

    function FocusInput() {
      const inputRef = useRef<HTMLInputElement>(null);

      useEffect(() => {
        inputRef.current?.focus();
      }, []);

      return <input ref={inputRef} placeholder="Auto-focused" />;
    }

    function MutableRef() {
      const countRef = useRef(0);

      const increment = () => {
        countRef.current += 1;
        console.log(countRef.current);
      };

      return <button onClick={increment}>Increment (no re-render)</button>;
    }
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`useRef<HTMLInputElement>(null)`** — For DOM refs. Initial value `null` because the element doesn't exist yet. `current` is `HTMLInputElement | null`.
    - **`inputRef.current?.focus()`** — Optional chaining. `current` is null before mount and after unmount.
    - **`useRef(0)`** — For mutable values. No generic needed; type is inferred. Updating `current` does not trigger re-render.
    - **`RefObject` vs `MutableRefObject`** — DOM refs are read-only `RefObject`; mutable refs are `MutableRefObject` with writable `current`.

---

## Generic Components

!!! ts57 "Const Type Parameters in Generic Components"
    TypeScript 5.7+ improves inference for generic components. When you pass `options={['light','dark']}` as a const, the type parameter can infer the literal union `'light' | 'dark'` for precise type safety.

### Concept (The "What")

A **generic component** has type parameters that flow through props. You can build a `Select<T>` that works with any option type, or a `List<T>` that renders items of type `T`.

### Context (The "Why")

Reusable components often work with "some type" of data. Generics preserve that type through the component so callers get full type inference.

=== "The Code"

    ```tsx
    // src/GenericSelect.tsx
    import React from 'react';

    interface SelectProps<T extends string> {
      options: T[];
      value: T;
      onChange: (value: T) => void;
      label?: string;
    }

    function Select<T extends string>({ options, value, onChange, label }: SelectProps<T>) {
      return (
        <div>
          {label && <label>{label}</label>}
          <select
            value={value}
            onChange={(e) => onChange(e.target.value as T)}
          >
            {options.map((opt) => (
              <option key={opt} value={opt}>{opt}</option>
            ))}
          </select>
        </div>
      );
    }

    // Usage - type is inferred as "light" | "dark"
    const [theme, setTheme] = useState<'light' | 'dark'>('light');
    <Select
      options={['light', 'dark']}
      value={theme}
      onChange={setTheme}
      label="Theme"
    />;
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`Select<T extends string>`** — Generic component. `T` must be a string (or string literal union) for `option` values.
    - **`SelectProps<T>`** — Props use the same type parameter. `value` and `onChange` stay in sync.
    - **`e.target.value as T`** — DOM gives `string`; we assert it's one of our options. Safe when options are controlled.
    - **Inference** — `options={['light','dark']}` makes `T` infer as `'light' | 'dark'`. `onChange` receives that type.

---

## Extending HTML Attributes and forwardRef

### Concept (The "What")

You can extend native HTML element props with `ComponentPropsWithoutRef<'button'>` or `ButtonHTMLAttributes<HTMLButtonElement>`. `forwardRef` forwards a ref to the underlying DOM element.

### Context (The "Why")

Wrapper components (e.g. a styled button) should accept all native button props. `forwardRef` lets parents pass a ref to the actual DOM node for focus management or measurement.

=== "The Code"

    ```tsx
    // src/Button.tsx
    import React, { forwardRef } from 'react';

    type ButtonProps = React.ComponentPropsWithoutRef<'button'> & {
      variant?: 'primary' | 'secondary';
    };

    const Button = forwardRef<HTMLButtonElement, ButtonProps>(
      function Button({ variant = 'primary', children, ...props }, ref) {
        return (
          <button
            ref={ref}
            className={variant}
            {...props}
          >
            {children}
          </button>
        }
    );

    // Usage with ref
    const buttonRef = useRef<HTMLButtonElement>(null);
    <Button ref={buttonRef} variant="secondary" onClick={() => buttonRef.current?.focus()}>
      Click
    </Button>
    ```

=== "The Terminal Output"

    ```bash
    $ npm run dev
    VITE v5.x.x  ready in 234 ms
    ➜  Local:   http://localhost:5173/
    ```

=== "The Explanation"

    - **`ComponentPropsWithoutRef<'button'>`** — All button props except `ref`. Includes `onClick`, `disabled`, `className`, etc.
    - **`& { variant?: ... }`** — Extends with custom props. Spread `...props` passes through native attributes.
    - **`forwardRef<HTMLButtonElement, ButtonProps>`** — First generic is ref type; second is props. The function receives `(props, ref)`.
    - **`ref={ref}`** — Forwards the ref to the underlying `<button>`.

---

## Running the Examples

Create a new Vite + React project with TypeScript:

```bash
npm create vite@latest my-react-app -- --template react-ts
cd my-react-app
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
| Props | Interface or inline type; `React.ReactNode` for children |
| Events | `ChangeEvent<HTMLInputElement>`, `FormEvent`, `MouseEvent` |
| Refs | `useRef<HTMLElement>(null)` for DOM; `useRef(value)` for mutable |
| Generic components | Type param on component and props; inference from usage |
| forwardRef | Pass ref to child DOM element; extend `ComponentPropsWithoutRef` |

React with TypeScript—typed props, events, refs, and generics—makes your components predictable and your editor your ally.
