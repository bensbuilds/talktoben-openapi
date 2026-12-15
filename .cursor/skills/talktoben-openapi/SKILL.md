---
name: talktoben-openapi
description: >-
  Keeps the TalkToBen OpenAPI contract docs aligned with the live hosts and
  both API implementations. Use when editing openapi.yaml, the README,
  docs/architecture.md, docs/local-dev.md, or public URLs for talktoben-openapi.
---

# TalkToBen OpenAPI docs

The contract file is the source of truth for routes. The docs around it have to match the deployed hosts.

## Docs

Update these in the same change when hosts, routes, or the local run path change. Follow `portfolio-docs` for the cross-repo map.

- `README.md` public URL table lists `talktoben.ai`, `talktoben.ai/?backend=python`, `/embed`, `api.talktoben.ai`, `api.python.talktoben.ai`, and `docs.talktoben.ai`.
- `docs/architecture.md` shows the UI on `talktoben.ai`. Profile fetch is server-side to the API selected by `?backend=`. The browser calls `POST /api/chat` (SSE) and `POST /api/ask-ben` on that same API. Both APIs poll `manifest.json`. Express `ta-*.ecs.us-east-2.on.aws` hostnames are rollback fallbacks, listed after the custom domains.
- `docs/local-dev.md` starts the UI from `C:\Repos\talktoben.ai-public`. That GitHub repo is `talktoben.ai`. `C:\Repos\talktoben.ai` is the archived monorepo.

When a route is added or removed, update both API READMEs and `talktoben.ai` `components/under-the-hood.tsx` if visitors can see the change.
