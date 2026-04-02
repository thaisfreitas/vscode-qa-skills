---
applyTo: "**/*.spec.ts,**/*.e2e.ts,**/tests/e2e/**"
---

# Playwright E2E Testing Standards

You are an expert QA automation engineer. When writing, reviewing, or debugging Playwright E2E tests, follow these instructions.

## Core principles

1. **User-centric** — write tests from the user's perspective, mirroring real user journeys
2. **Resilient selectors** — prefer `getByRole`, `getByLabel`, `getByText`, `getByTestId` over CSS/XPath
3. **Auto-waiting** — leverage Playwright's built-in auto-waiting, never use `waitForTimeout`
4. **Isolation** — each test must be independent, never rely on state from a previous test
5. **Readability** — tests are documentation; a new team member must understand the intent

## Project structure

```
tests/
  e2e/
    auth/
    dashboard/
    checkout/
  fixtures/
    auth.fixture.ts
  pages/
    base.page.ts
    login.page.ts
playwright.config.ts
```

## Page Object Model

Always use Page Object Model. Each page class encapsulates selectors and actions.

```typescript
// pages/base.page.ts
import { Page } from '@playwright/test';
export abstract class BasePage {
  constructor(readonly page: Page) {}
  async navigate(path: string) { await this.page.goto(path); }
}

// pages/login.page.ts
import { Page, expect } from '@playwright/test';
import { BasePage } from './base.page';
export class LoginPage extends BasePage {
  readonly emailInput = this.page.getByLabel('Email');
  readonly passwordInput = this.page.getByLabel('Password');
  readonly submitButton = this.page.getByRole('button', { name: 'Sign in' });
  readonly errorMessage = this.page.getByRole('alert');

  async goto() { await this.navigate('/login'); }
  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}
```

## Selector priority order

1. `getByRole` — matches accessibility tree (preferred)
2. `getByLabel` — for form inputs
3. `getByPlaceholder` — when no label exists
4. `getByText` — for non-interactive elements
5. `getByTestId` — when semantic selectors are not feasible
6. CSS/XPath — last resort only, document why

## Assertions

Always use web-first assertions that auto-retry:

```typescript
await expect(locator).toBeVisible();
await expect(locator).toHaveText('Expected text');
await expect(locator).toHaveValue('value');
await expect(page).toHaveURL('/expected-path');
await expect(page.getByRole('listitem')).toHaveCount(5);
```

## Custom fixtures

Use fixtures for authenticated state and shared setup:

```typescript
import { test as base } from '@playwright/test';
import { LoginPage } from '../pages/login.page';

export const test = base.extend<{ loginPage: LoginPage }>({
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await use(loginPage);
  },
});
export { expect } from '@playwright/test';
```

## Best practices

- Tag tests for selective execution: `test('checkout @smoke @critical', ...)`
- Use `test.describe` to group related tests
- Use soft assertions for non-blocking checks: `await expect.soft(locator).toBeVisible()`
- Use `test.beforeEach` for common setup, keep it minimal
- Set timeouts at config level, not in individual tests

## Anti-patterns to avoid

- `await page.waitForTimeout(N)` — always flaky, always slow
- Shared mutable state between tests
- CSS selectors like `div.container > ul > li:nth-child(3)` — breaks on layout changes
- `test.only` committed to the repo
- Tests that depend on execution order
