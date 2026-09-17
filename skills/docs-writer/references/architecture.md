# Architecture Overview Template

Purpose: give a reader who already knows how to code, but not this system, a mental model of how it's put together — before they touch anything.

```markdown
# <System name> Architecture

## Overview

One or two paragraphs: what this system does, who/what depends on it, and the
single sentence a newcomer should internalize before reading further (e.g.
"this is a request-response API with an async worker for anything over 2s").

## Components

For each major component/service:

### <Component name>

- **Responsibility**: what it owns, in one sentence
- **Entry points**: how it's invoked (HTTP routes, queue topics, CLI, cron)
- **Key dependencies**: what it talks to, and why (not just a name-drop list)
- **Location**: path in the repo, or repo name if this is one of several

## Data flow

Walk through the 1-3 flows that matter most (e.g. "a user request," "an
async job"). Prefer a sequence or flow diagram (see mermaid-diagrams skill)
over a prose walkthrough once there are more than ~3 hops.

## Data storage

What's persisted, where, and why that storage choice was made (link to the
ADR if one exists — don't re-explain the tradeoff here).

## Key design decisions

Bullet the decisions that shape how someone should extend this system, each
linking to its ADR if one exists:

- Decision — link to ADR, or one-line rationale if no ADR exists
- Decision — link to ADR, or one-line rationale if no ADR exists

## Cross-cutting concerns

Only include what's actually non-obvious for this system:

- **Auth/authz**: how it works, where it's enforced
- **Error handling**: conventions, where errors surface
- **Observability**: what's logged/traced, where to look during an incident
- **Configuration**: how environment-specific behavior is controlled

## Known limitations / in-progress work

State plainly what's incomplete or mid-migration, so a reader doesn't mistake
the current shape for the intended one.

## Related docs

- Link to ADRs, runbooks, module reference docs, and the C4 diagram if one
  exists.
```

## Notes

- If a system-context or container-level diagram would help, generate it with
  the `c4-architecture` skill and embed/link it here — don't hand-draw an
  informal box diagram in this doc.
- This is a living document. When you revisit a system for unrelated work and
  notice its architecture doc is stale, flag it — don't silently let it drift
  from the code.
