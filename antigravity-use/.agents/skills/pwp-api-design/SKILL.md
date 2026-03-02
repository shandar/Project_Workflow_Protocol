---
name: api-design
version: 0.3.0
description: API design standards for AI agents — consistent, predictable, documented endpoints.
extends: Project Workflow Protocol
---

# API Design Skill

This skill defines standards for designing and reviewing APIs. Whether building a REST API, GraphQL schema, or internal service interface, consistency and predictability are non-negotiable.

## API Design Principles

1. **Consistency over cleverness.** Every endpoint should follow the same patterns. A developer who knows one endpoint should be able to guess the next.
2. **Predictability over flexibility.** Predictable APIs are easier to consume, test, debug, and document.
3. **Explicit over implicit.** Errors should be clear. Status codes should be correct. Response shapes should be documented.

## REST API Conventions

### URL Structure
```
GET    /api/v1/{resources}          → List resources
GET    /api/v1/{resources}/{id}     → Get single resource
POST   /api/v1/{resources}          → Create resource
PUT    /api/v1/{resources}/{id}     → Replace resource
PATCH  /api/v1/{resources}/{id}     → Partial update
DELETE /api/v1/{resources}/{id}     → Delete resource
```

**Rules:**
- Resources are **plural nouns**: `/users`, `/orders`, `/products`
- No verbs in URLs: `/users/123` not `/getUser/123`
- Nested resources for clear ownership: `/users/123/orders`
- Max nesting depth: 2 levels (`/users/123/orders/456` — no deeper)
- Query parameters for filtering, sorting, pagination: `/users?role=admin&sort=created&page=2`

### HTTP Status Codes

| Code | Meaning | When to Use |
|------|---------|------------|
| **200** | OK | Successful GET, PUT, PATCH |
| **201** | Created | Successful POST that creates a resource |
| **204** | No Content | Successful DELETE |
| **400** | Bad Request | Invalid input, missing required fields |
| **401** | Unauthorized | Missing or invalid authentication |
| **403** | Forbidden | Authenticated but insufficient permissions |
| **404** | Not Found | Resource doesn't exist |
| **409** | Conflict | Duplicate resource, state conflict |
| **422** | Unprocessable Entity | Valid syntax but semantic errors |
| **429** | Too Many Requests | Rate limit exceeded |
| **500** | Internal Server Error | Unhandled server exception |

### Response Envelope

Use a consistent response shape for all endpoints:

```json
// Success
{
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 142
  }
}

// Error
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      { "field": "email", "message": "Must be a valid email address" }
    ]
  }
}
```

### Pagination

```
GET /api/v1/users?page=2&per_page=20

Response includes:
{
  "data": [...],
  "meta": {
    "page": 2,
    "per_page": 20,
    "total": 142,
    "total_pages": 8
  }
}
```

For cursor-based pagination (better for large datasets):
```
GET /api/v1/events?cursor=abc123&limit=20

Response includes:
{
  "data": [...],
  "meta": {
    "next_cursor": "def456",
    "has_more": true
  }
}
```

### Filtering & Sorting

```
GET /api/v1/products?category=electronics&min_price=100&sort=-created_at

Convention:
- Filter by field name: ?field=value
- Sort ascending: ?sort=field
- Sort descending: ?sort=-field
- Multiple sorts: ?sort=-created_at,name
```

## Versioning

- Include version in URL path: `/api/v1/...`
- Major version changes only when breaking backward compatibility
- Minor improvements (new fields, new endpoints) don't require a version bump
- Old versions supported for at least 6 months after deprecation notice

## Input Validation

- Validate **at the boundary** — every incoming request is validated before business logic
- Return **specific errors** — tell the caller exactly what's wrong and where
- Validate **types, ranges, formats, and required fields**
- Reject **unknown fields** or explicitly ignore them (never silently process unexpected input)

## Documentation

Every API should have:
- **Endpoint reference** — URL, method, parameters, request/response examples
- **Authentication** — how to authenticate, token format, refresh mechanism
- **Error codes** — complete list of error codes and their meanings
- **Rate limits** — limits per endpoint or globally, headers indicating remaining quota
- **Changelog** — what changed between versions

Prefer machine-readable formats: OpenAPI/Swagger for REST, SDL for GraphQL.

## Review Checklist

```markdown
- [ ] URLs use plural nouns, no verbs
- [ ] HTTP status codes are correct and specific
- [ ] Response shape is consistent across all endpoints
- [ ] Error responses include code, message, and details
- [ ] Input validation happens at the boundary
- [ ] Pagination implemented for list endpoints
- [ ] Authentication required on protected endpoints
- [ ] Rate limiting configured
- [ ] API documented (OpenAPI or equivalent)
```

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Do This Instead |
|-------------|---------------|----------------|
| Verbs in URLs | Breaks REST convention, unpredictable | Use HTTP methods for actions |
| 200 for everything | Clients can't distinguish success from failure | Use correct status codes |
| Leaking internal errors | Security risk, confusing for consumers | Return safe, structured error responses |
| No pagination | Performance bomb on large datasets | Always paginate list endpoints |
| Breaking changes without versioning | Breaks all existing consumers | Version the API, deprecate gracefully |
