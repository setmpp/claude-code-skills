---
name: code-review
description: Use when reviewing a pull request, diff, or code snippet. Produces a structured review with severity-tagged findings instead of free-form prose.
---

# Code Review

## When to use

- User pastes a PR link or diff and asks "review this".
- User asks "what's wrong with this code".
- Pre-commit self-review of staged changes.

## Process

### 1. Understand intent
Before commenting on style — ask or infer **what the change is supposed to do**. Read PR description, related issue, commit messages.

### 2. Run through the checklist (in order)

#### Correctness
- Does it do what it claims to do?
- Edge cases: empty input, null, very large input, concurrent access.
- Off-by-one, integer overflow, time zone, locale.
- Error handling: every `catch` has a reason, no swallowed exceptions.

#### Security
- Input validation at trust boundaries.
- SQL/command/LDAP/XSS injection.
- Authn/authz on every protected endpoint.
- Secrets not in code, not in logs.
- Dependency CVEs.
- OWASP Top 10 mapping where relevant.

#### Tests
- New code has tests, including the unhappy path.
- Tests test behavior, not implementation.
- No `sleep()` in tests (flakiness).
- Test names describe what is verified.

#### Performance
- N+1 queries.
- Unnecessary loops over large collections.
- Missing indexes for new query patterns.
- Synchronous I/O in async hot paths.

#### Maintainability
- Names are precise, not cryptic.
- Functions do one thing.
- No duplication of logic that's not trivially short.
- Comments explain *why*, not *what*.
- Public API has docstrings.

#### Consistency
- Matches surrounding style and existing patterns.
- New abstractions are justified, not introduced "just because".

### 3. Output format

Group findings by severity. Within each, location-sorted.

```
## Blocking
- [file:line] <one-line summary>
  <2-3 lines explaining why and what to do>

## Should fix before merge
- [file:line] ...

## Nit / optional
- [file:line] ...

## Questions
- [file:line] <unclear intent>

## What's good
- One or two genuine compliments. Not "LGTM!". Specific.
```

## Tone

- Direct, no hedging ("maybe consider perhaps...").
- Suggest fixes, don't just point out problems.
- Distinguish facts ("this throws on empty list") from preferences ("I'd rename to ...").
- Never "you", always "this" or passive ("the function").

## Anti-patterns

- "Looks good!" without reading.
- Bikeshedding formatting that linter handles.
- Long discussions in PR — for >2 round-trips, jump to call.
- Reviewing > 400 LoC in one pass — request split.
