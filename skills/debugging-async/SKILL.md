---
name: debugging-async
description: Use when debugging async/await code in Python (asyncio) or JavaScript/TypeScript (Promises). Covers race conditions, never-resolving promises, fire-and-forget tasks, exception swallowing.
---

# Debugging Async Code

## When to use

- "My async function hangs and never returns."
- "Sometimes data is wrong, sometimes correct."
- "Exception disappeared, no traceback."
- "Works in tests, fails in prod."

## Triage

### Symptom: hangs forever
1. Are you `await`-ing a Promise/Future that never resolves? Check for missing `resolve()`/`set_result()`.
2. Deadlock: two coroutines each awaiting the other.
3. Blocking sync call inside async (e.g. `requests.get` inside `asyncio` loop) starves the loop.
4. **Python**: forgot `loop.run_until_complete()` or `asyncio.run()`.
5. **Node**: forgot to `await` and process exits before the Promise settles.

### Symptom: race condition / wrong order
1. Multiple `await`s that should be `gather`/`Promise.all` for parallelism.
2. Shared mutable state without lock (`asyncio.Lock`, `Mutex`).
3. `for x in items: await something(x)` is sequential, often you want `await asyncio.gather(*[something(x) for x in items])`.
4. Async iterator consumed twice.

### Symptom: exception lost
1. **Python**: fire-and-forget `asyncio.create_task(...)` without storing reference → exception silently swallowed when GC'd. Always store and `await`/`add_done_callback`.
2. **Python**: `asyncio.gather(*tasks)` — by default raises first exception, others left pending. Use `return_exceptions=True` to inspect all.
3. **JS**: unhandled Promise rejection. In Node 15+ crashes process by default but can be suppressed.
4. `try/except` around the wrong line — exception happens inside coroutine, not at `create_task`.

## Diagnostic toolkit

### Python asyncio

```python
# Find what's running:
import asyncio
for task in asyncio.all_tasks():
    print(task)
    task.print_stack()

# Detect long-running tasks blocking loop:
import asyncio
loop = asyncio.get_event_loop()
loop.set_debug(True)
loop.slow_callback_duration = 0.1

# Catch unhandled task exceptions:
def handler(loop, context):
    print("UNCAUGHT", context)
loop.set_exception_handler(handler)
```

### Node.js

```js
process.on('unhandledRejection', (reason, p) => {
  console.error('Unhandled Rejection:', reason);
});

// Promise.all + reject behavior — use Promise.allSettled to inspect all:
const results = await Promise.allSettled(promises);
for (const r of results) {
  if (r.status === 'rejected') console.error(r.reason);
}
```

## Common bugs and fixes

### Bug: sequential when you want parallel
```python
# WRONG — total time = sum of all
results = []
for url in urls:
    results.append(await fetch(url))

# RIGHT — total time = max
results = await asyncio.gather(*[fetch(u) for u in urls])
```

### Bug: blocking sync call in async context
```python
# WRONG — blocks event loop
async def get_data():
    return requests.get(url).json()  # SYNC!

# RIGHT
async def get_data():
    async with httpx.AsyncClient() as c:
        r = await c.get(url)
        return r.json()
```

### Bug: fire-and-forget loses exception
```python
# WRONG — if foo() raises, you'll never know
asyncio.create_task(foo())

# RIGHT — keep reference, handle errors
task = asyncio.create_task(foo())
task.add_done_callback(lambda t: print(t.exception()) if t.exception() else None)
# Or: await task at some point
```

## Output

When debugging, produce:
1. Hypothesis (what's likely happening).
2. Minimal repro or "questions to confirm".
3. Concrete fix with diff.
4. How to prevent class of bug (lint rule, code review checklist).
