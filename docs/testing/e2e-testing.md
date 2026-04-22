# E2E Testing

End-to-end (E2E) tests simulate real user behavior: they drive a browser or CLI, interact with the full application, and assert on visible outcomes. E2E tests are the slowest and most expensive, but they provide the highest confidence that critical user flows work. This chapter covers Playwright and Cypress, the two dominant tools for browser-based E2E testing in TypeScript.

!!! danger "E2E Tests Are Slow"
    Run E2E tests in CI, not on every save. Focus on critical flows (login, checkout, signup) and keep the suite small to avoid flakiness and long feedback loops.

## What You Will Learn

- **E2E testing concepts** — when to use E2E vs unit/integration
- **Playwright** — setup, selectors, assertions, and page object pattern
- **Cypress** — setup, commands, intercepts, and best practices
- **Browser automation** — clicking, typing, waiting, and debugging
- **CI integration** — running E2E tests in pipelines

## Prerequisites

You should understand unit and integration testing from previous chapters. Familiarity with HTML, CSS selectors, and async/await is assumed.

---

## Concept: E2E Testing

### The "What"

**E2E tests** run your application in a real (or headless) browser, perform user actions (click, type, navigate), and assert on the resulting UI or network behavior. They exercise the full stack: frontend, backend, database, and any external services.

### The "Why"

Unit and integration tests use mocks and in-process servers. They cannot catch bugs in the real rendering pipeline, JavaScript errors in the browser, or CSS/layout issues. E2E tests verify that the system works from the user's perspective. Use them sparingly for the most critical flows (login, checkout, signup) because they are slow and brittle.

---

## Playwright

Playwright is a modern E2E framework by Microsoft. It supports Chromium, Firefox, and WebKit, runs tests in parallel, and has excellent TypeScript support.

### Setup

=== "The Code"

    ```bash
    npm init -y
    npm install -D @playwright/test
    npx playwright install
    ```

    ```typescript
    // playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

=== "The Explanation"

    - **`testDir: './e2e'`** — Where Playwright looks for test files.
    - **`webServer`** — Starts your dev server before tests; shuts it down after.
    - **`fullyParallel: true`** — Runs tests in parallel.

=== "The Terminal Output"

    ```bash
    npx playwright install
    # Downloading browsers...
    # chromium, firefox, webkit installed
    ```

### The Code: A Complete E2E Test

=== "The Code"

    ```typescript
    // e2e/login.spec.ts
    import { test, expect } from '@playwright/test';

    test.describe('Login flow', () => {
      test('user can log in with valid credentials', async ({ page }) => {
        await page.goto('/login');

        await page.getByLabel('Email').fill('alice@example.com');
        await page.getByLabel('Password').fill('secret123');
        await page.getByRole('button', { name: 'Sign in' }).click();

        await expect(page).toHaveURL(/\/dashboard/);
        await expect(page.getByText('Welcome, Alice')).toBeVisible();
      });

      test('shows error for invalid credentials', async ({ page }) => {
        await page.goto('/login');

        await page.getByLabel('Email').fill('wrong@example.com');
        await page.getByLabel('Password').fill('wrong');
        await page.getByRole('button', { name: 'Sign in' }).click();

        await expect(page.getByText('Invalid email or password')).toBeVisible();
        await expect(page).toHaveURL(/\/login/);
      });
    });
    ```

=== "The Explanation"

    - **`page.goto('/login')`** — Navigates. Uses `baseURL` from config, so full URL is `http://localhost:3000/login`.
    - **`getByLabel`** — Finds inputs by associated label. Resilient to DOM changes.
    - **`getByRole('button', { name: 'Sign in' })`** — Finds button by accessible role and name.
    - **`expect(page).toHaveURL(/\/dashboard/)`** — Asserts current URL matches regex.
    - **`expect(...).toBeVisible()`** — Waits for element to be visible (auto-retries).
    - **`webServer`** — Playwright can start your dev server before tests and shut it down after.

=== "The Terminal Output"

    ```bash
    npx playwright test e2e/login.spec.ts

    Running 2 tests using 1 worker

      ✓ [chromium] › login.spec.ts:4:1 › Login flow › user can log in with valid credentials (1.2s)
      ✓ [chromium] › login.spec.ts:4:1 › Login flow › shows error for invalid credentials (0.8s)

    2 passed (2.1s)
    ```

---

## Playwright: Selectors and Waiting

=== "The Code"

    ```typescript
    // e2e/selectors.spec.ts
    import { test, expect } from '@playwright/test';

    test('selector strategies', async ({ page }) => {
      await page.goto('/products');

      // By role (preferred for accessibility)
      const submitBtn = page.getByRole('button', { name: 'Add to cart' });

      // By label
      const searchInput = page.getByLabel('Search products');

      // By placeholder
      const emailInput = page.getByPlaceholder('you@example.com');

      // By test id (when no semantic selector fits)
      const productList = page.getByTestId('product-list');

      // CSS selector (last resort)
      const firstProduct = page.locator('.product-card').first();

      // Chaining and waiting
      await searchInput.fill('widget');
      await expect(productList).toContainText('Widget');
    });
    ```

=== "The Explanation"

    - **`getByRole`** — Preferred for accessibility; matches ARIA roles.
    - **`getByLabel`** — Finds by associated `<label>`.
    - **`getByTestId`** — Use when no semantic selector fits; add `data-testid` to elements.
    - **`locator(...).first()`** — CSS selector as last resort.

=== "The Terminal Output"

    ```bash
    npx playwright test e2e/selectors.spec.ts
    # ✓ [chromium] › selectors.spec.ts:4:1 › selector strategies (0.5s)
    ```

### Auto-Waiting

Playwright automatically waits for elements to be actionable before interacting. No need for `sleep` in most cases:

```typescript
await page.getByRole('button', { name: 'Submit' }).click();
// Playwright waits for: visible, stable, enabled, not obscured
```

---

## Playwright: Page Object Pattern

For maintainability, encapsulate page structure in page objects:

!!! note "Page Object Benefits"
    Page objects centralize selectors and actions. When the UI changes, you update one place instead of every test.

=== "The Code"

    ```typescript
    // e2e/pages/LoginPage.ts
    import { type Page } from '@playwright/test';

    export class LoginPage {
      constructor(private page: Page) {}

      async goto() {
        await this.page.goto('/login');
      }

      async login(email: string, password: string) {
        await this.page.getByLabel('Email').fill(email);
        await this.page.getByLabel('Password').fill(password);
        await this.page.getByRole('button', { name: 'Sign in' }).click();
      }

      async expectError(message: string) {
        await this.page.getByText(message).waitFor({ state: 'visible' });
      }
    }
    ```

    ```typescript
    // e2e/login-with-pom.spec.ts
    import { test, expect } from '@playwright/test';
    import { LoginPage } from './pages/LoginPage';

    test('login with page object', async ({ page }) => {
      const loginPage = new LoginPage(page);
      await loginPage.goto();
      await loginPage.login('alice@example.com', 'secret123');

      await expect(page).toHaveURL(/\/dashboard/);
    });
    ```

=== "The Explanation"

    - **`LoginPage` class** — Encapsulates `/login` page structure and actions.
    - **`login(email, password)`** — Reusable method; tests stay concise.
    - **`expectError`** — Helper for error assertions.

=== "The Terminal Output"

    ```bash
    npx playwright test e2e/login-with-pom.spec.ts
    # ✓ [chromium] › login-with-pom.spec.ts:4:1 › login with page object (0.9s)
    ```

---

## Cypress

Cypress is another popular E2E framework. It runs in the same run loop as the application, which simplifies debugging but limits multi-tab scenarios.

### Setup

=== "The Code"

    ```bash
    npm install -D cypress
    npx cypress open  # Opens Cypress UI for the first time
    ```

    ```typescript
    // cypress.config.ts
    import { defineConfig } from 'cypress';

    export default defineConfig({
      e2e: {
        baseUrl: 'http://localhost:3000',
        setupNodeEvents(on, config) {
          // implement node event listeners here
        },
      },
    });
    ```

=== "The Explanation"

    - **`baseUrl`** — Prepended to `cy.visit()` paths.
    - **`setupNodeEvents`** — For plugins; can be empty initially.

=== "The Terminal Output"

    ```bash
    npx cypress open
    # Opens interactive Cypress UI
    ```

### The Code: A Complete Cypress Test

=== "The Code"

    ```typescript
    // cypress/e2e/login.cy.ts
    describe('Login flow', () => {
      beforeEach(() => {
        cy.visit('/login');
      });

      it('user can log in with valid credentials', () => {
        cy.get('[data-testid="email"]').type('alice@example.com');
        cy.get('[data-testid="password"]').type('secret123');
        cy.get('button[type="submit"]').click();

        cy.url().should('include', '/dashboard');
        cy.contains('Welcome, Alice').should('be.visible');
      });

      it('shows error for invalid credentials', () => {
        cy.get('[data-testid="email"]').type('wrong@example.com');
        cy.get('[data-testid="password"]').type('wrong');
        cy.get('button[type="submit"]').click();

        cy.contains('Invalid email or password').should('be.visible');
        cy.url().should('include', '/login');
      });
    });
    ```

=== "The Explanation"

    - **`cy.visit('/login')`** — Navigates. Uses `baseUrl` from config.
    - **`cy.get('[data-testid="email"]')`** — Finds element. Cypress retries until it exists.
    - **`.type('...')`** — Types into the element. Use `.clear()` first if the field has a default.
    - **`cy.url().should('include', '/dashboard')`** — Assertion on the current URL.
    - **`cy.contains('Welcome, Alice')`** — Finds element by text content.

=== "The Terminal Output"

    ```bash
    npx cypress run
    #   Login flow
    #     ✓ user can log in with valid credentials (1234ms)
    #     ✓ shows error for invalid credentials (567ms)
    #
    #   2 passing (2s)
    ```

---

## Cypress: Intercepting Network Requests

Cypress can stub API responses to avoid depending on a real backend:

=== "The Code"

    ```typescript
    // cypress/e2e/products.cy.ts
    describe('Product list', () => {
      it('displays products from API', () => {
        cy.intercept('GET', '/api/products', {
          statusCode: 200,
          body: [
            { id: 1, name: 'Widget', price: 9.99 },
            { id: 2, name: 'Gadget', price: 19.99 },
          ],
        }).as('getProducts');

        cy.visit('/products');

        cy.wait('@getProducts');
        cy.contains('Widget').should('be.visible');
        cy.contains('Gadget').should('be.visible');
      });
    });
    ```

=== "The Explanation"

    - **`cy.intercept`** — Stubs the GET request to `/api/products` with a fixed response.
    - **`cy.wait('@getProducts')`** — Waits for the intercepted request to complete before asserting.

=== "The Terminal Output"

    ```bash
    npx cypress run --spec "cypress/e2e/products.cy.ts"
    #   Product list
    #     ✓ displays products from API (234ms)
    #
    #   1 passing (1s)
    ```

---

## Playwright vs Cypress

| Aspect | Playwright | Cypress |
|--------|------------|---------|
| **Architecture** | Out-of-process, multiple browsers | In-browser, single tab |
| **Parallelism** | Native parallel workers | Limited |
| **Multi-tab** | Supported | Not supported |
| **Speed** | Generally faster | Can be slower |
| **Debugging** | Trace viewer, screenshots | Time-travel debugger |
| **API style** | Async/await | Chained commands |
| **TypeScript** | First-class | Well supported |

!!! tip "Choosing a Tool"
    For new projects, Playwright is often the better choice: faster, multi-browser, and modern async API. Cypress excels at debugging and has a large ecosystem. Both are production-ready.

---

## Running E2E Tests

### Playwright

```bash
# Run all tests
npx playwright test

# Run in headed mode (see the browser)
npx playwright test --headed

# Run a specific file
npx playwright test e2e/login.spec.ts

# Debug mode
npx playwright test --debug
```

### Cypress

```bash
# Open interactive UI
npx cypress open

# Run headless (CI)
npx cypress run
```

---

## CI Integration

### GitHub Actions (Playwright)

```yaml
# .github/workflows/e2e.yml
name: E2E Tests
on: [push]
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
```

---

## Summary

| Topic | Key Idea |
|-------|----------|
| **E2E purpose** | Verify full user flows in a real browser |
| **Playwright** | Multi-browser, parallel, async/await, `webServer` support |
| **Cypress** | In-browser, time-travel debug, `cy.intercept` for stubbing |
| **Selectors** | Prefer `getByRole`, `getByLabel`; use `data-testid` when needed |
| **Waiting** | Rely on auto-waiting; avoid fixed `sleep` |
| **Page objects** | Encapsulate page structure for maintainability |
| **CI** | Run headless; install browser deps in the pipeline |

E2E tests are your safety net for critical paths. Keep the suite small, stable, and focused on the flows that matter most to users.
