# Operational Runbook Template

Purpose: written for someone mid-incident or mid-deploy, with limited
patience for exposition. Every step should be copy-pasteable; every decision
point should be explicit. This documents an *existing, already-built*
system's operations — if the system itself is being designed, that's the
architecture doc, not this one.

```markdown
# <Procedure name> Runbook

## When to use this

The specific trigger — an alert name, a symptom, a scheduled task — that
sends someone to this doc. Be concrete: "PagerDuty alert `api-5xx-rate-high`
fires," not "when the API seems slow."

## Prerequisites

Access/permissions/tools needed before starting (production DB access,
deploy credentials, VPN, etc.) — so someone isn't mid-incident discovering
they can't proceed.

## Procedure

Numbered, sequential, copy-pasteable:

1. Step with exact command:
   ```bash
   <command>
   ```
   What to expect if it worked. What it means if it didn't.

2. Next step...

Branch explicitly when a step's outcome forks the procedure:

> If `<observed condition>`: go to [Step X].
> If `<other condition>`: go to [Step Y].

## Verification

How to confirm the procedure actually resolved the issue — a metric to
check, a log line to grep for, a health-check endpoint to hit.

## Rollback

If this procedure can go wrong, how to undo it. If it can't be rolled back,
say that explicitly rather than leaving it unaddressed.

## Escalation

Who/where to escalate to if this runbook doesn't resolve the issue, and what
information to hand off (don't make the next person re-diagnose from
scratch).

## Related

Links to the architecture doc for the system involved, related runbooks, and
the alert/monitor definition if one exists.
```

## Notes

- Write it as though the reader is stressed and skimming — short imperative
  steps beat paragraphs. Put the most likely fix first if there's a known
  common cause.
- Test the procedure (or at least each command) before publishing; a runbook
  step that doesn't work during a real incident is actively harmful.
- When an incident happens and a step in this runbook was wrong, missing, or
  slower than expected, that's a required-update signal — fix the runbook
  before closing the incident, not "someday."
