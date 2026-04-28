---
name: testing-pyramid
description: Use when planning test strategy for a new feature or service, or when the test suite is slow/flaky. Decides what to test at unit/integration/e2e level and in what proportion.
---

# Testing Pyramid

## When to use

- Greenfield project, deciding test layout.
- Test suite takes 20+ minutes to run.
- Flaky tests, mostly e2e.
- Coverage high but bugs still slip to prod.
- "Should I mock this or use real Postgres?"

## The pyramid

```
        /\
       /e2e\         ~5%   slow, brittle, expensive, but verify real flows
      /------\
     / integ  \      ~20%  real DB, real HTTP, no UI; one feature at a time
    /----------\
   /   unit     \    ~75%  pure functions, fast, isolated, lots of edge cases
  /--------------\
```

Numbers are rough — adjust to your domain. Library: more unit, less e2e. Internal SaaS with complex flows: more integration.

## Per-layer guidance

### Unit tests
- Test ONE function/method.
- No I/O, no network, no DB, no clock.
- Mock external dependencies but **not** the code under test.
- Run in milliseconds. Whole unit suite < 30s.
- Cover edge cases: empty, null, max, min, boundary, unicode, concurrency.
- Use property-based testing (Hypothesis, fast-check) for pure functions.

### Integration tests
- Test ONE feature across components — service + repo + DB, or controller + handler + middleware.
- Use real dependencies where reasonable: testcontainers for Postgres/Redis, mock only external SaaS.
- Each test is independent: setup own data, teardown after.
- Run in seconds. Suite < 5min.
- Test happy path + 1-2 error paths per feature.

### End-to-end tests
- Test critical user journeys (signup → checkout → confirmation).
- Real browser via Playwright/Cypress, real backend, seeded DB.
- Treat them as smoke tests, not as a way to cover edge cases.
- Run in minutes. Keep < 20 critical scenarios.
- If e2e is the only place where a bug would be caught — your unit/integration coverage is wrong.

## Decision tree

| Question | Answer | Test type |
|----------|--------|-----------|
| Does this function have I/O? | No | Unit |
| Does it touch a database? | Yes, single repo | Integration with testcontainers |
| Does it span multiple services? | Yes | Integration with mocked HTTP |
| Does correctness depend on UI rendering? | Yes | E2E |
| Is this a regression? | Always | Add unit test covering the bug specifically |

## What NOT to test

- Framework internals (don't test that Django ORM saves to DB).
- Pure data classes/types.
- Trivial getters/setters.
- Code you don't own (library internals).

## Anti-patterns

- **Mocking everything** in unit tests until tests assert mock calls, not behavior. You've tested the mock, not the code.
- **Database in unit tests** — slow, flaky, you're doing integration tests poorly.
- **Inverting the pyramid** (mostly e2e) — slow CI, flaky, hard to debug failures.
- **Snapshot tests for everything** — they catch incidental changes, not intentional ones. Use sparingly.
- **Test names like `test_user_1`** — every test name should describe what is verified: `test_user_signup_with_existing_email_returns_409`.

## Output

When asked to design a test strategy:
1. List use cases / features.
2. For each: which layer covers it, what scenarios.
3. Estimate suite size and runtime.
4. Identify shared test fixtures and infra (testcontainers, factories).
