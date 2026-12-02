# TalkToBen OpenAPI contract

Single source of truth for the TalkToBen HTTP API.

Implementations:

- [`talktoben-api-go`](https://github.com/bensbuilds/talktoben-api-go) (reference)
- [`talktoben-api-python`](https://github.com/bensbuilds/talktoben-api-python)

Each API repo keeps a **vendored copy** of [`openapi.yaml`](openapi.yaml) for local builds and offline work. CI on those repos **fails if the copy drifts** from this file on `main`.

## Change process

1. Edit `openapi.yaml` here (PR to this repo).
2. Copy the updated file into both API repos (or open PRs that bump the vendored copy).
3. Implement behavior in Go first, then Python.

Do **not** invent a second knowledge layout or fork the private `talktoben-knowledge` store per language.

## UI

[`talktoben.ai`](https://github.com/bensbuilds/talktoben.ai) hand-maintains TypeScript types that must stay aligned with this contract (`lib/profile.ts`, chat client types).

## Architecture

See [`docs/architecture.md`](docs/architecture.md) (Mermaid diagram, repo map, deploy shape, and where screenshots live).

## Local stack

See [`docs/local-dev.md`](docs/local-dev.md) for running the API + UI against a private knowledge checkout.

## Public URLs

| Surface | URL |
| --- | --- |
| Chat UI (Go) | `https://talktoben.ai` |
| Chat UI (Python) | `https://python.talktoben.ai` |
| Embed | `https://talktoben.ai/embed` |
| Go API | `https://api.talktoben.ai` |
| Python API | `https://api.python.talktoben.ai` |
