---
name: writing-docs
description: Use when writing or improving README, CHANGELOG, ADR, or library docs. Focuses on what users actually need: how to install, how to use, why it exists.
---

# Writing Docs That People Read

## When to use

- New library/CLI/service needs a README.
- README exists but users keep asking the same questions.
- Major change deserves a CHANGELOG entry.
- Architectural decision needs to be recorded.

## README structure

A good README answers, in this order:

1. **What** — one sentence. What problem does this solve?
2. **Why this and not X** — 2-3 lines. What's the alternative, why this one.
3. **Install** — copy-pastable command, no preamble.
4. **Quickstart** — minimal working example. Must run as-is.
5. **Common use cases** — 3-5 short examples covering 80% of usage.
6. **Configuration** — table or list of options with defaults.
7. **Troubleshooting** — top 3-5 issues users hit.
8. **Contributing** — link to CONTRIBUTING.md.
9. **License**.

### What to skip
- Long bio of the author.
- History of the project.
- Roadmap (link to issues instead).
- Marketing language ("revolutionary", "blazingly fast" without numbers).
- Badges that don't add info (build status fine; "made with love" — no).

## Code examples

- Self-contained: imports + setup + the actual call.
- Realistic input. Not `foo`, `bar`. Use a real domain (orders, users).
- Show the output below the code.
- Test your examples. Stale examples are worse than no examples.

```python
# GOOD
from mylib import fetch_orders
orders = fetch_orders(customer_id="c_123", since="2026-01-01")
print(orders[0])
# {'id': 'o_abc', 'total': 49.99, 'status': 'paid'}

# BAD
result = mylib.do(x, y)  # what is x? what is y?
```

## CHANGELOG

Use [Keep a Changelog](https://keepachangelog.com/) format:

```markdown
## [1.2.0] - 2026-04-15
### Added
- `--json` flag for `parse` command (#42)
### Changed
- Default timeout reduced from 30s to 10s
### Deprecated
- `parse_legacy()`, will be removed in 2.0. Use `parse()`.
### Removed
- Python 3.8 support
### Fixed
- Crash on empty input (#51)
### Security
- Patched ReDoS in URL validator (CVE-2026-1234)
```

Audience: users upgrading. Each line should answer "do I need to change anything?".

## ADR (Architecture Decision Record)

Short doc capturing one significant decision. File `docs/adr/0007-use-postgres-not-mongo.md`:

```markdown
# 0007. Use PostgreSQL, not MongoDB

Date: 2026-04-28
Status: Accepted

## Context
Need to store orders. Each order has variable line items, occasional analytics.

## Decision
Use PostgreSQL with JSONB columns for variable parts.

## Consequences
+ Strong consistency, transactions across orders/payments.
+ JSONB gives flexibility without losing SQL.
- Team needs to learn JSONB syntax.
- Harder horizontal scaling than Mongo.
```

One ADR = one decision. Status: Proposed → Accepted → Superseded by ADR-N.

## Style

- Active voice: "Run `make test`", not "Tests can be run by".
- Second person: "you", not "the user".
- No exclamation marks.
- No emojis except in section headers if it really helps scan.
- Code blocks always have language: ```` ```python ```` not ```` ``` ````.

## Output

When generating docs:
1. Confirm intent (README? CHANGELOG entry? ADR?).
2. Use the relevant template above.
3. Fill from real code (read it), not from imagination.
4. Test all code blocks at least visually for syntax.
