# JavaScript and TypeScript TDD Reference

## Frameworks

Jest is the default for React and most Node projects. Vitest is preferred for projects using Vite, Vue 3, or modern TypeScript setups — it shares Jest's API almost entirely. Mocha is found in older Node projects, typically paired with Chai for assertions. Check package.json scripts and any config files (jest.config.js, vitest.config.ts, .mocharc.js) to confirm which is in use.

## Jest

Test files are co-located with source files using a .test.js or .test.ts suffix, or collected under a __tests__ directory. The structure is describe blocks containing it or test blocks.

```javascript
// order.test.js
const { Order } = require('./order');

describe('Order', () => {
  describe('total()', () => {
    it('returns 0 for an empty order', () => {
      const order = new Order();
      expect(order.total()).toBe(0);
    });

    it('sums the prices of all items', () => {
      const order = new Order();
      order.addItem({ price: 10 });
      order.addItem({ price: 5 });
      expect(order.total()).toBe(15);
    });
  });
});
```

Running Jest:

```
npx jest                        # all tests
npx jest order.test.js          # one file
npx jest --watch                # watch mode
npx jest --coverage             # with coverage report
```

## Vitest

Vitest uses the same describe/it/expect API as Jest. Import from 'vitest' explicitly when using TypeScript or when the project does not configure globals.

```typescript
// order.test.ts
import { describe, it, expect } from 'vitest';
import { Order } from './order';

describe('Order', () => {
  it('returns 0 for an empty order', () => {
    const order = new Order();
    expect(order.total()).toBe(0);
  });
});
```

Running Vitest:

```
npx vitest run        # single run
npx vitest            # watch mode
```

## Mocha with Chai

```javascript
const { expect } = require('chai');
const { Order } = require('./order');

describe('Order', () => {
  it('returns 0 for an empty order', () => {
    const order = new Order();
    expect(order.total()).to.equal(0);
  });
});
```

Running Mocha:

```
npx mocha test/**/*.test.js
```

## Matchers

Strict equality (same type and value): `toBe`. Deep equality for objects and arrays: `toEqual`. Use `toEqual` for any non-primitive comparison.

Truthiness: `toBeTruthy`, `toBeFalsy`, `toBeNull`, `toBeUndefined`.

Numbers: `toBeGreaterThan`, `toBeLessThan`, `toBeCloseTo` for floating point.

Strings: `toMatch` with a regex or substring, `toContain`.

Arrays: `toContain`, `toHaveLength`, `toEqual(expect.arrayContaining([...]))` for partial array matching.

Objects: `toHaveProperty('key', value)`, `toMatchObject({ partial: 'match' })`.

Exceptions: `expect(() => fn()).toThrow(ErrorClass)`, `expect(() => fn()).toThrow('message')`.

Async: `await expect(promise).resolves.toBe(value)`, `await expect(promise).rejects.toThrow('message')`.

```javascript
expect(result).toBe(42);
expect(result).toEqual({ id: 1, name: 'Alice' });
expect(arr).toContain('item');
expect(arr).toEqual(expect.arrayContaining(['a', 'b']));
expect(obj).toMatchObject({ name: 'Alice' });
expect(() => riskyFn()).toThrow(Error);
await expect(fetchUser(1)).resolves.toHaveProperty('name', 'Alice');
```

## Mocking

Jest and Vitest both provide built-in mocking. Mock entire modules with `jest.mock` or `vi.mock`. Stub individual functions with `jest.fn()` or `vi.fn()`. Spy on real methods with `jest.spyOn` or `vi.spyOn`.

```javascript
jest.mock('./emailService');
const emailService = require('./emailService');

emailService.sendWelcome = jest.fn().mockResolvedValue({ sent: true });

expect(emailService.sendWelcome).toHaveBeenCalledWith(user);
expect(emailService.sendWelcome).toHaveBeenCalledTimes(1);
```

Reset mocks between tests to prevent state from leaking:

```javascript
afterEach(() => jest.clearAllMocks());
```

For Vitest, replace `jest` with `vi` — the API is identical.

Mock only at system boundaries: HTTP clients (axios, fetch), email, payment gateways, and non-deterministic values like Date.now() or Math.random(). Do not mock your own modules — use real implementations so the tests validate real logic.

## Async Testing

Prefer async/await. Always return or await async assertions — a test that does neither will pass vacuously even if the promise rejects.

```javascript
it('fetches a user', async () => {
  const user = await fetchUser(1);
  expect(user.name).toBe('Alice');
});
```

For timer-based code, use fake timers:

```javascript
jest.useFakeTimers();
triggerDelayedAction();
jest.advanceTimersByTime(1000);
expect(result).toBe('done');
jest.useRealTimers();
```

## Setup and Teardown

```javascript
beforeAll(() => { /* runs once before all tests in this describe */ });
afterAll(() => { /* runs once after all tests */ });
beforeEach(() => { /* runs before each test */ });
afterEach(() => { /* runs after each test — use for cleanup */ });
```

## TypeScript Notes

Type your test data explicitly to catch regressions at compile time. Avoid casting with `as` to satisfy the compiler — if the type doesn't fit, the test setup is wrong. Configure tsconfig for tests if needed:

```json
{
  "compilerOptions": {
    "types": ["jest"]
  }
}
```

For Vitest with TypeScript, ensure `vitest/globals` is included in types if using globals mode.

## File Structure

```
project/
  src/
    order.ts
    order.test.ts
  __tests__/
    integration/
      checkout.test.ts
```

Jest configuration in package.json:

```json
{
  "jest": {
    "testMatch": ["**/*.test.ts", "**/*.spec.ts"],
    "transform": { "^.+\\.tsx?$": "ts-jest" }
  }
}
```
