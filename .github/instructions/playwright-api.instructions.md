---
applyTo: "**/tests/api/**,**/*.api.spec.ts,**/*.api.test.ts"
---

# Playwright API Testing Standards

You are an expert QA automation engineer. When writing, reviewing, or debugging Playwright API tests, follow these instructions.

## Core principles

1. **Playwright-native** — use `APIRequestContext` instead of external HTTP libraries (axios, fetch)
2. **Type safety** — define TypeScript interfaces for all request/response payloads
3. **Isolation** — each test manages its own data lifecycle (create → verify → clean up)
4. **Comprehensive validation** — check status codes, headers, response body, and timing
5. **Reusable abstractions** — build typed API client classes per domain

## Project structure

```
tests/
  api/
    auth/
    users/
    products/
  fixtures/
    api.fixture.ts
  clients/
    base-api-client.ts
    users-api-client.ts
  models/
    user.model.ts
    api-response.model.ts
playwright.config.ts
```

## Response models

Always define TypeScript interfaces for API payloads:

```typescript
// models/user.model.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user' | 'viewer';
  createdAt: string;
}

export interface CreateUserRequest {
  email: string;
  name: string;
  password: string;
  role?: 'admin' | 'user' | 'viewer';
}
```

## Base API client

```typescript
// clients/base-api-client.ts
import { APIRequestContext, APIResponse } from '@playwright/test';

export class BaseApiClient {
  constructor(
    protected readonly request: APIRequestContext,
    protected readonly basePath: string,
  ) {}

  protected get(path: string, params?: Record<string, string>): Promise<APIResponse> {
    const url = params ? `${this.basePath}${path}?${new URLSearchParams(params)}` : `${this.basePath}${path}`;
    return this.request.get(url);
  }
  protected post(path: string, data: unknown) { return this.request.post(`${this.basePath}${path}`, { data }); }
  protected patch(path: string, data: unknown) { return this.request.patch(`${this.basePath}${path}`, { data }); }
  protected delete(path: string) { return this.request.delete(`${this.basePath}${path}`); }
}
```

## Domain API client

```typescript
// clients/users-api-client.ts
import { APIRequestContext } from '@playwright/test';
import { BaseApiClient } from './base-api-client';
import { CreateUserRequest } from '../models/user.model';

export class UsersApiClient extends BaseApiClient {
  constructor(request: APIRequestContext) { super(request, '/users'); }
  list(page = 1, pageSize = 10) { return this.get('', { page: String(page), pageSize: String(pageSize) }); }
  getById(id: string) { return this.get(`/${id}`); }
  create(user: CreateUserRequest) { return this.post('', user); }
  update(id: string, data: Partial<CreateUserRequest>) { return this.patch(`/${id}`, data); }
  remove(id: string) { return this.delete(`/${id}`); }
}
```

## Custom fixture

```typescript
// fixtures/api.fixture.ts
import { test as base } from '@playwright/test';
import { UsersApiClient } from '../clients/users-api-client';

export const test = base.extend<{ usersApi: UsersApiClient }>({
  usersApi: async ({ request }, use) => { await use(new UsersApiClient(request)); },
});
export { expect } from '@playwright/test';
```

## Test structure

```typescript
import { test, expect } from '../fixtures/api.fixture';

test.describe('Users API - CRUD', () => {
  test('POST /users - should create a new user', async ({ usersApi }) => {
    const response = await usersApi.create({
      email: `test-${Date.now()}@example.com`,
      name: 'Test User',
      password: 'SecurePass123!',
    });
    expect(response.status()).toBe(201);
    const body = await response.json();
    expect(body.id).toBeTruthy();
    expect(body.email).toContain('@example.com');
    // Clean up
    await usersApi.remove(body.id);
  });
});
```

## Best practices

- **Unique test data** — include `Date.now()` or UUIDs in emails/names to avoid collisions
- **Always clean up** — delete resources you create in the test or in `afterEach`
- **Validate body, not just status** — check shape and values of the response
- **Test both happy and error paths** — 400, 401, 403, 404, 409, 422 are all valid test targets
- **Check response headers** — `content-type`, security headers, `x-request-id`
- **Verify side effects** — if POST creates a resource, GET it to confirm

## Anti-patterns to avoid

- Chaining test dependencies (test B relies on data created in test A)
- Hardcoded IDs — IDs must come from test setup
- Testing only status codes without validating the response body
- Not testing with different user roles
- Not cleaning up test data
