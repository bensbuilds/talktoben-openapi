# ADR 0001: Dedicated OpenAPI contract repo

## Status

Accepted

## Context

After splitting the monorepo, Go and Python each shipped an identical `openapi.yaml`. Duplication invites silent drift. A git submodule is awkward on Windows and for casual portfolio clones.

## Decision

Own the contract in `bensbuilds/talktoben-openapi`. API repos vendor a copy and CI diffs against `main` of this repo. Go remains the reference *implementation*; this repo remains the reference *document*.

## Consequences

Contract changes are visible as their own PRs. Implementations must deliberately bump their vendored file. Offline clones still build because the YAML is checked into each API repo.
