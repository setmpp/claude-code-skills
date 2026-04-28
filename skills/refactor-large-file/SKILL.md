---
name: refactor-large-file
description: Use when refactoring a file over ~500 lines, splitting a monolithic module, or extracting reusable parts. Emphasizes safety: tests first, small reversible steps, no behavior changes mixed with structural changes.
---

# Refactor a Large File

## When to use

- File grew past 500-1000 lines and is hard to navigate.
- Multiple unrelated concerns in one module.
- Adding a feature requires touching every part of a god-class.
- Test file has 2000 lines and runs slow.

## Hard rule

**Refactoring and behavior change never happen in the same commit.** Pure renames/moves/extractions in one PR. New features in another. Reviewers and `git bisect` will thank you.

## Workflow

### 1. Map current state
- List top-level symbols (classes, functions, constants).
- Group them by responsibility (what data they touch, what subsystem).
- Note circular dependencies between groups.

### 2. Ensure tests cover the surface
- Run coverage. Anything below 70% on the file: write characterization tests first (tests that lock in current behavior, even if behavior is weird).
- Run tests, note timing baseline.

### 3. Plan the split
Choose ONE axis at a time:
- **By domain** (orders/, users/, payments/).
- **By layer** (api/, service/, repository/, model/).
- **By stability** (stable_core/ vs experimental/).

Sketch target structure on paper before touching code.

### 4. Execute in small steps

Each step:
1. One mechanical operation (extract function, move class, rename).
2. Run tests.
3. Commit.

Order:
1. Extract pure functions first (no side effects, easy to move).
2. Move private helpers next to their main caller.
3. Split into new files, keep imports working via re-exports from old file.
4. Update callers to import from new locations.
5. Remove re-exports from old file.
6. Delete old file if empty.

### 5. Verify
- Tests still green.
- Public API unchanged (run integration tests).
- Imports look reasonable (no circular).
- Diff is reviewable: ideally no logic changes, only moves.

## Tools

- **Python**: `rope`, `pylance` rename, `ruff --select=I` for imports.
- **JS/TS**: VS Code rename symbol, `ts-prune` for dead exports, `madge --circular`.
- **General**: `git mv` to preserve history when relocating files.

## Anti-patterns

- "Big bang" rewrite from scratch. Always incremental.
- Mixing refactor with bug fix. Fix bug first on main, then refactor.
- Refactoring without tests. You're flying blind.
- Splitting by file size, not by responsibility. 200-line file with one job > 50-line file that bridges two unrelated concerns.
- Premature abstraction: extract only when you have 3 real call sites, not 1 imagined.

## Output

When asked to plan a refactor:
1. Current pain (specific lines/symbols).
2. Proposed target structure.
3. Step-by-step sequence (each step independently green).
4. Risks and rollback plan.
