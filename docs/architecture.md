# TalkToBen architecture

```mermaid
flowchart LR
  visitor[Visitor browser]
  ui[Next.js on ECS<br/>talktoben.ai or python.talktoben.ai]
  goApi[talktoben-api-go<br/>api.talktoben.ai]
  pyApi[talktoben-api-python<br/>api.python.talktoben.ai]
  contract[talktoben-openapi]
  s3[(Private S3<br/>knowledge bucket)]
  knowledge[talktoben-knowledge<br/>private GitHub]
  openai[OpenAI]

  visitor -->|HTTPS| ui
  ui -->|GET /api/profile<br/>server-side, Go host| goApi
  ui -->|GET /api/profile<br/>server-side, Python host| pyApi
  visitor -->|POST /api/chat SSE<br/>POST /api/ask-ben<br/>POST /api/role-overlays| goApi
  visitor -->|same routes<br/>on python.talktoben.ai| pyApi
  goApi -->|reads content, polls manifest.json| s3
  pyApi -->|reads content, polls manifest.json| s3
  goApi --> openai
  pyApi --> openai
  knowledge -->|Actions sync, manifest.json last| s3
  contract -.->|vendored + CI drift check| goApi
  contract -.->|vendored + CI drift check| pyApi
```

## Placement of docs visuals

| Artifact | Where | Why |
| --- | --- | --- |
| Architecture (Mermaid) | This file + READMEs that link here | Lives with the contract; no binary assets |
| UI screenshots | [`talktoben.ai/docs/images/`](https://github.com/bensbuilds/talktoben.ai/tree/main/docs/images) | Product surface people open first |
| Local run steps | [`local-dev.md`](local-dev.md) | Shared by all public repos |

Go remains the **default** API (`NEXT_PUBLIC_API_BASE_URL` on `talktoben.ai`). `python.talktoben.ai` is the same Next.js image wired to the Python API (`NEXT_PUBLIC_PYTHON_API_BASE_URL`). Both APIs share this OpenAPI contract and the S3 knowledge layout.

Both APIs also share a DynamoDB counter, `talktoben-rate-limit`, keyed by client address, route, and window. Chat allows 10 requests per minute and 30 per five minutes. Ask Ben allows 3 per hour. Creating a role overlay allows 5 per hour. A regional WAF web ACL on the Express ALB sheds floods before a task sees them (10 chat requests per minute, 30 per five minutes, and 10 Ask Ben requests per 10 minutes). An empty `RATE_LIMIT_TABLE` uses an in-process counter for local runs. A counter outage lets chat continue and refuses Ask Ben and role overlay creates. Set a monthly hard limit on the OpenAI project as well. Terraform does not manage that cap.

`https://docs.talktoben.ai` is a static Scalar page in [`site/`](../site/). It fetches this file from `main` and sends Test Request calls straight to the selected server. Both APIs allow that exact origin.

| Surface | Public URL |
| --- | --- |
| UI (Go) | `https://talktoben.ai` |
| UI (Python) | `https://python.talktoben.ai` |
| Go API | `https://api.talktoben.ai` |
| Python API | `https://api.python.talktoben.ai` |
| API reference | `https://docs.talktoben.ai` |

Express hostnames are rollback fallbacks:

| Service | Express URL |
| --- | --- |
| Web | `https://ta-db184434d1bd4364a8a4bb7221b64281.ecs.us-east-2.on.aws` |
| Go API | `https://ta-6963d15ec9a74f99817cc152ca13b4b9.ecs.us-east-2.on.aws` |
| Python API | `https://ta-27d1d9538e1945a2a79a4d5de9c1286b.ecs.us-east-2.on.aws` |