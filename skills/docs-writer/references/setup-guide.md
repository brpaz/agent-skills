# Setup / Onboarding Guide Template

Purpose: get a contributor with zero context on this repo — but a working dev
machine — to a running local instance and their first successful change.
Assume nothing about this specific project; do assume general dev tool
familiarity.

```markdown
# Developer Setup Guide

## Prerequisites

List exact tool + version requirements (language runtime, package manager,
Docker, etc.) — pull these from the project's actual pinned versions
(`.nvmrc`, `.tool-versions`, `devenv.nix`, `go.mod`, etc.), don't guess.

## Getting the code

```bash
git clone <repo-url>
cd <repo-dir>
```

## Environment setup

If the project uses devenv/direnv/nix, say so and give the one command that
enters it. Otherwise list manual steps.

```bash
<dependency install command>
```

### Environment variables

Point at `.env.example` if one exists rather than re-listing every var here;
only call out the ones a new contributor must set before anything will run
(e.g. which ones have no safe default).

## Running it locally

```bash
<run command>
```

What "it's working" looks like — a URL, a log line, an expected output.

## Running tests

```bash
<test command>
```

## Common local workflows

The 2-4 things a contributor does most often in their first week: running a
single test, seeding local data, connecting to a local DB, hitting the API
with a sample request. Give runnable commands, not descriptions.

## Project structure

A short orientation, not a full file tree — where to find the pieces someone
touches soon after onboarding (routes, main business logic, tests, config).
Link to the architecture doc for the full picture rather than duplicating it.

## Troubleshooting

Only include issues that have actually bitten contributors — the error text
verbatim and the fix. Don't speculate about hypothetical failures.

## Where to go next

Link to: architecture overview, contribution conventions (commit style,
branch naming, PR process), and any first-issue / good-first-task pointer if
the project has one.
```

## Notes

- If the repo-root `README.md` already has a "Quick Start," this guide is the
  deeper version of that — link back to the README rather than repeating its
  content, and keep this guide as the canonical source once it exists.
- Test every command in this doc actually runs before publishing it; a setup
  guide that doesn't work on the first try erodes trust in all the other docs.
