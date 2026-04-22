# TypeScript Mastery

This is a **comprehensive, A–Z "Live-Code" style book for TypeScript 5.7+** designed to take you from TypeScript fundamentals to production-ready applications with modern patterns, type safety, and architectural best practices.

The content is structured for progressive learning: complete runnable examples, real-world scenarios, and deep dives into TypeScript's most powerful features.

## Who This Is For

- Developers transitioning from JavaScript to TypeScript
- Engineers building type-safe frontend and backend applications
- Team leads establishing TypeScript standards and patterns
- Anyone wanting to master TypeScript 5.7+ features and modern tooling

!!! ts57 "Baseline for this book"
    TypeScript 5.7+ only. Stage 3 decorators, `satisfies` operator, const type parameters, `using` declarations, and `NoInfer` utility type are treated as the modern baseline.

## What You Will Build Mastery In

| Domain | Outcome |
|--------|---------|
| **Type System** | Master unions, intersections, generics, conditional types, and mapped types for precise type modeling |
| **Modern Features** | Use Stage 3 decorators, `satisfies`, const type parameters, and explicit resource management |
| **Architecture** | Design modular projects with clean boundaries, path mapping, and project references |
| **Testing** | Build comprehensive test suites with Vitest/Jest, type-level testing, and TDD workflows |
| **Frontend** | Create type-safe React and Vue applications with proper state management |
| **Backend** | Build production APIs with Express and NestJS, including auth, validation, and database integration |
| **Production** | Deploy, monitor, and optimize TypeScript applications for real-world scale |

## Recommended Learning Tracks

Choose one track and follow it end-to-end:

1. **Fundamentals Track**
   - [Setup & Installation](getting-started/setup-installation.md)
   - [Hello TypeScript](getting-started/hello-typescript.md)
   - [Basic Types](getting-started/basic-types.md)
   - [Functions](getting-started/functions.md)
   - [Objects & Interfaces](getting-started/objects-interfaces.md)

2. **Type System Mastery Track**
   - [Advanced Types](architecture/advanced-types.md)
   - [Generics](architecture/generics.md)
   - [Type Guards](architecture/type-guards.md)
   - [Utility Types](architecture/utility-types.md)
   - [Advanced Generics](advanced/advanced-generics.md)

3. **Modern TypeScript Track**
   - [Decorators](architecture/decorators.md)
   - [Type Inference](advanced/type-inference.md)
   - [Branded Types](advanced/branded-types.md)
   - [Metaprogramming](advanced/metaprogramming.md)

4. **Full-Stack Development Track**
   - [React with TypeScript](frontend/react-typescript.md)
   - [State Management](frontend/state-management.md)
   - [Express Advanced](backend/express-advanced.md)
   - [NestJS Introduction](backend/nestjs-introduction.md)
   - [REST APIs](backend/rest-apis.md)

5. **Production Engineering Track**
   - [Testing Introduction](testing/testing-introduction.md)
   - [Build Tooling](production/build-tooling.md)
   - [Deployment](production/deployment.md)
   - [Monitoring](production/monitoring.md)
   - [Security](production/security.md)

## Core TypeScript 5.7+ Direction

| Area | Direction |
|------|-----------|
| **Language** | TypeScript 5.7+ features used in real examples (Stage 3 decorators, `satisfies`, const type parameters, `using`) |
| **Configuration** | Modern `tsconfig.json` with `strict: true`, `moduleResolution: "bundler"` or `"NodeNext"`, and ESM-first |
| **Type Safety** | Discriminated unions, type guards, branded types, and exhaustiveness checking for runtime safety |
| **Patterns** | Builder pattern, dependency injection, event emitters, and metaprogramming for maintainable code |
| **Testing** | Type-level testing, TDD approach, and comprehensive coverage with Vitest/Jest |
| **Frontend** | React and Vue with full type safety, generic components, and typed state management |
| **Backend** | Express and NestJS with type-safe routes, DTOs, validation, and database integration |

## How to Run the Examples

```bash
# Install TypeScript 5.7+
npm install -g typescript

# Run examples directly
npx tsx example.ts

# Or compile and run
npx tsc example.ts
node example.js
```

Most examples are self-contained and can be run with `npx tsx <filename>.ts`.

## Standards Used In This Book

- Complete runnable files with no `...` or pseudo-code placeholders
- "Concept → Context → Code → Analysis" flow in each chapter
- MkDocs Material tabs: "The Code", "The Explanation", "The Terminal Output"
- TypeScript 5.7+ features demonstrated throughout
- Explicit admonitions for best practices, dangers, and new features

## Prerequisites

- **JavaScript fundamentals**: Variables, functions, objects, arrays, control flow
- **Node.js basics**: Installing packages, running scripts, understanding `package.json`
- **Command line**: Basic terminal navigation and commands
- **Programming concepts**: Types, functions, OOP or functional programming basics

No prior TypeScript experience required. We start from the beginning.

## Start Here

- **New to TypeScript**: [Setup & Installation](getting-started/setup-installation.md)
- **Know the basics**: Jump to [Advanced Types](architecture/advanced-types.md) or [Decorators](architecture/decorators.md)
- **Building an app**: Go to [React with TypeScript](frontend/react-typescript.md) or [Express Advanced](backend/express-advanced.md)
- **Production focus**: Start with [Testing Introduction](testing/testing-introduction.md) or [Build Tooling](production/build-tooling.md)
