# 07. Testing: Structured Quality Assurance

> **Goal:** Define when, what, and how to test — so that verification is built into the code, not bolted on after.

Testing is not verification. Verification (module 03) is the gate before merging. Testing is the **discipline of encoding expectations into code** so that regressions are caught automatically and confidence compounds over time.

## Philosophy

- **Test behavior, not implementation.** Tests should survive refactors. If you rename an internal function and a test breaks, the test was wrong.
- **Tests are documentation.** A well-named test suite tells the next developer what the code is supposed to do.
- **Diminishing returns are real.** 80% meaningful coverage beats 100% checkbox coverage. Test the paths that matter.
- **Flaky tests are worse than no tests.** A test that passes sometimes erodes trust in the entire suite. Fix or delete.

## Test Pyramid

Distribute testing effort intentionally:

```
         /  E2E  \         ← Few: critical user journeys only
        /----------\
       / Integration \     ← Some: API boundaries, data flows, component interactions
      /----------------\
     /      Unit        \  ← Many: pure functions, business logic, utilities
    /--------------------\
```

| Layer | What It Tests | Speed | Quantity |
|-------|--------------|-------|----------|
| **Unit** | Pure functions, utilities, isolated logic | Fast (ms) | Many |
| **Integration** | Component interactions, API endpoints, database queries | Medium (s) | Some |
| **E2E** | Full user journeys through the real UI | Slow (min) | Few |

## What to Test

### Always Test
- Business logic and calculations
- Data transformations and parsing
- Edge cases: empty inputs, null values, boundary conditions
- Error paths: what happens when things fail
- API contracts: request/response shapes
- Auth and permission logic

### Test With Judgment
- Component rendering (test behavior, not snapshot every div)
- Form validation rules
- State transitions
- Navigation flows

### Rarely Test
- Third-party library internals (trust the library, mock the boundary)
- Pure styling (visual regression tools handle this better)
- One-line getters or trivial pass-through functions
- Framework boilerplate

## Naming Conventions

### File Naming
```
src/
├── utils/
│   ├── formatCurrency.ts
│   └── formatCurrency.test.ts      ← co-located
├── components/
│   ├── InvoiceTable.tsx
│   └── InvoiceTable.test.tsx        ← co-located
└── __tests__/
    └── integration/
        └── checkout-flow.test.ts    ← integration tests in dedicated folder
```

### Test Case Naming

Use the pattern: `it('should {expected behavior} when {condition}')`

```
describe('formatCurrency')
  it('should format positive numbers with two decimals')
  it('should return "$0.00" when given zero')
  it('should handle negative numbers with a minus prefix')
  it('should throw when given NaN')
```

## Test Data

- **Use factories, not fixtures.** Generate test data with defaults that can be overridden per test.
- **No production data in tests.** Use realistic but synthetic data.
- **Isolate test state.** Each test sets up and tears down its own state. No test depends on another.
- **Name test data clearly.** `validUser`, `expiredToken`, `emptyCart` — not `testData1`.

## When to Write Tests

| Scenario | Approach |
|----------|----------|
| New business logic | Write tests alongside implementation |
| Bug fix | Write a failing test that reproduces the bug, then fix it |
| Refactoring | Ensure tests exist before refactoring (safety net) |
| Exploratory/prototype | Skip tests, but flag as untested in the plan |
| Performance-critical path | Add benchmark tests with baseline thresholds |

## Running Tests

```bash
# Unit + integration
npm test

# Watch mode during development
npm test -- --watch

# Coverage report
npm test -- --coverage

# Specific file
npm test -- path/to/file.test.ts
```

## Coverage Targets

| Context | Target | Rationale |
|---------|--------|-----------|
| Business logic / utils | 90%+ | These are the most testable and most critical |
| API routes / controllers | 80%+ | Integration tests cover the important paths |
| UI components | 60%+ | Test behavior and interactions, not every render path |
| Overall project | 70%+ | Meaningful floor that compounds confidence |

Coverage is a compass, not a destination. A project at 70% with thoughtful tests is better than 95% with shallow assertions.

> **Solo Mode:** Focus on business logic tests and the one happy-path E2E for your critical user journey. Skip component-level tests until the API stabilizes. A solo developer's time is the scarcest resource — invest it in tests that catch real bugs, not tests that validate HTML structure.

## Quick Checklist

- [ ] New business logic has corresponding tests
- [ ] Bug fixes include a regression test
- [ ] Tests are named descriptively (behavior + condition)
- [ ] Test data is synthetic, isolated, and clearly named
- [ ] No test depends on another test's state
- [ ] Flaky tests are fixed or removed
- [ ] Coverage targets are met for the changed code
- [ ] `npm test` passes with exit code 0

---

**Related:** [03-Verification](./03-verification.md) · [02-Execution](./02-execution.md) · [AI: 04-Verification Duties](./ai-agents/04-verification-duties.md)
