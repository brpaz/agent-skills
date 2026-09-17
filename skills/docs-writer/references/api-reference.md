# API Reference Template

Purpose: a Markdown reference for an internal or external API consumer, when
the project doesn't generate this from OpenAPI/Swagger (if it does, prefer
fixing/extending that generated spec instead of hand-writing a parallel doc
that will drift from it).

```markdown
# <API name> Reference

## Base URL / versioning

Base URL per environment, and how versioning works (path, header, etc.).

## Authentication

How callers authenticate, what credential type, where it's obtained. Never
include a real key/secret/token — use an obvious placeholder.

## Errors

The error envelope shape, and the status-code/error-code conventions that
apply across every endpoint, so each endpoint section below doesn't need to
repeat them.

## Endpoints

For each endpoint:

### `<METHOD> <path>`

What it does, in one sentence.

**Request**

| Field | Type | Required | Description |
|---|---|---|---|
| | | | |

```json
// example request body, if applicable
```

**Response**

```json
// example success response
```

**Errors**

| Status | Code | Meaning |
|---|---|---|
| | | |

**Example**

```bash
curl ...
```
```

## Notes

- Group endpoints by resource, in the order a consumer would actually use
  them (create before update before delete), not alphabetically.
- Every example request/response should be real — copied from an actual call
  or test fixture — not a plausible-looking invention. A wrong example is
  worse than no example.
- Rate limits, pagination conventions, and idempotency behavior belong in a
  shared section up top, not repeated per endpoint, unless one endpoint
  genuinely diverges from the norm.
