# TalkToBen architecture

```mermaid
flowchart LR
  visitor[Visitor browser]
  ui[talktoben.ai<br/>Next.js on ECS]
  goApi[talktoben-api-go<br/>ECS Express]
  pyApi[talktoben-api-python<br/>ECS Express]
  contract[talktoben-openapi]
  s3[(Private S3<br/>knowledge bucket)]
  knowledge[talktoben-knowledge<br/>private GitHub]
  openai[OpenAI]

  visitor -->|HTTPS| ui
  ui -->|GET /api/profile<br/>server-side| goApi
  visitor -->|POST /api/chat SSE| goApi
  visitor -.->|optional swap| pyApi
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

Go remains the **default** API the UI is baked against (`NEXT_PUBLIC_API_BASE_URL`). Python is a parallel showcase backend with the same OpenAPI + S3 layout:

| Backend | Public URL |
| --- | --- |
| Go (default) | `https://ta-6963d15ec9a74f99817cc152ca13b4b9.ecs.us-east-2.on.aws` |
| Python | `https://ta-27d1d9538e1945a2a79a4d5de9c1286b.ecs.us-east-2.on.aws` |
| UI | `https://ta-db184434d1bd4364a8a4bb7221b64281.ecs.us-east-2.on.aws` |