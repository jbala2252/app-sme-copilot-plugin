# Coding Standards

## Architecture & Layering
- Controller -> Service -> Repository boundaries.
- DTO mapping rules (never expose persistence entities directly).

## Error Handling & Observability
- Standard exception hierarchy and global error handler.
- Structured logging format and mandatory correlation IDs.

## Forbidden Anti-Patterns
- Unbounded in-memory caches/maps without eviction policies.
- Unclosed streams/connections or unremoved `ThreadLocal` variables.
- Swallowed exceptions or missing timeouts on external HTTP/DB calls.
