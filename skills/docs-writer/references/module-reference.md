# Module / Component Reference Template

Purpose: document a subsystem, package, or module for someone who needs to
use it or modify it, but doesn't want to read all its source to find out
what's safe to call.

```markdown
# <Module name>

## Purpose

One or two sentences: what this module is responsible for, and — just as
important — what it's explicitly *not* responsible for, if that boundary is
easy to get wrong.

## Location

`<path/in/repo>`

## Public interface

For each function/class/type a caller outside this module is meant to use:

### `<signature>`

- What it does and when to call it
- Parameters (only non-obvious ones — skip restating a self-explanatory type)
- Return value / errors it can raise, and what a caller should do about them
- Example call, pulled from or matching real usage in the codebase

Skip internal/private members entirely — this is a reference for callers,
not a code walkthrough.

## Dependencies

What this module depends on (internal modules, external services, key
libraries) and why — helps a reader judge blast radius before changing it.

## Configuration

Any config keys/env vars this module reads, with defaults and what changing
them affects.

## Extension points

If this module is designed to be extended (plugins, interfaces to implement,
hooks), document the contract new implementations must satisfy.

## Gotchas

Non-obvious constraints, invariants, or failure modes a caller needs to know
— the kind of thing that isn't visible from the signature alone (ordering
requirements, thread-safety, idempotency, rate limits).
```

## Notes

- Pull signatures directly from the source — don't reconstruct them from
  memory or infer them from a docstring that may be stale.
- If the module already has interface-level comments/docstrings that are
  accurate, this doc should point to the "why" and "how it fits with the rest
  of the system" that comments can't carry — not restate what a docstring
  already says.
