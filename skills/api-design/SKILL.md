---
name: api-design
description: Use when designing a new REST or GraphQL API, reviewing API design, or restructuring existing endpoints. Covers resource modeling, versioning, error format, pagination, idempotency.
---

# API Design

## When to use

- Adding a new endpoint group to existing service
- Designing API for a new service from scratch
- Reviewing PR that adds/changes public API surface
- Migrating from RPC-style to RESTful or vice versa

## Decision checklist

### 1. Resource modeling
- Nouns, not verbs. `/orders` not `/getOrders`.
- Plural collections, singular by id: `/orders`, `/orders/{id}`.
- Nest only one level deep: `/orders/{id}/items`. Deeper = flatten via query params.
- Cross-resource actions: dedicated endpoint, e.g. `POST /transfers` not `POST /accounts/{id}/transfer`.

### 2. HTTP methods
- `GET` — safe, idempotent, no body changes server state.
- `POST` — create, non-idempotent unless using idempotency key.
- `PUT` — full replace, idempotent. Client sends complete resource.
- `PATCH` — partial update. Use JSON Merge Patch (RFC 7396) or JSON Patch (RFC 6902), document which.
- `DELETE` — idempotent. 204 on success, 404 if already gone is acceptable.

### 3. Status codes
- 200 success with body, 201 created with Location header, 204 success no body.
- 400 client validation, 401 missing auth, 403 forbidden, 404 not found, 409 conflict, 422 semantic validation.
- 429 rate limit with `Retry-After` header.
- 500 unexpected, 503 transient. Never expose stack traces.

### 4. Error format
Standardize on RFC 7807 (Problem Details):
```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient funds",
  "status": 422,
  "detail": "Account 12345 has balance 10.00, requested 50.00",
  "instance": "/orders/abc123"
}
```

### 5. Pagination
- Cursor-based for streams: `?cursor=...&limit=50` returns `{data, next_cursor}`.
- Offset only for small bounded lists (admin UIs): `?offset=0&limit=50`.
- Always include `total` only if cheap to compute.

### 6. Versioning
- URL path `/v1/` or `Accept: application/vnd.example.v1+json`.
- Never break v1 silently. Add fields = OK. Remove/rename = new version.

### 7. Idempotency
- All non-idempotent endpoints accept `Idempotency-Key` header.
- Server stores key + response for 24h, returns cached response on retry.

### 8. Filtering, sorting, sparse fieldsets
- `?filter[status]=active&sort=-created_at&fields=id,name`.
- Or simpler: `?status=active&sort=-created_at`.
- Document the syntax explicitly.

## Anti-patterns

- `GET /api?action=delete` — never overload GET.
- 200 with `{"error": "..."}` body — use proper status code.
- Returning array at root — wrap in object: `{"data": [...]}` for forward compat.
- Putting auth tokens in URL path/query.
- Inconsistent casing (snake_case vs camelCase) in same API.

## Output

When invoked, produce:
1. Resource model (entities, relations).
2. Endpoint table: method, path, purpose, request, response, status codes.
3. Error catalog (which errors each endpoint can return).
4. Open questions for the user.
