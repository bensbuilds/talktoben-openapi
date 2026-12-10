# Run TalkToBen locally

Two terminals (API + UI). Content comes from a private `talktoben-knowledge` checkout — never from the public API repos.

## 1. API (Go reference)

```powershell
cd C:\Repos\talktoben-api-go
$env:CONTENT_DIR = "C:\Repos\talktoben-knowledge"
$env:CORS_ALLOWED_ORIGIN = "http://localhost:3000"
$env:CHAT_PROVIDER = "stub"   # or set OPENAI_API_KEY for real replies
go run ./cmd/server
```

Smoke:

```powershell
curl.exe http://localhost:8080/health
curl.exe http://localhost:8080/api/profile
curl.exe "http://localhost:8080/api/profile?for=example"
```

Optional FastAPI twin on the same port (stop Go first):

```powershell
cd C:\Repos\talktoben-api-python
uv sync --extra dev
$env:CONTENT_DIR = "C:\Repos\talktoben-knowledge"
uv run uvicorn app.main:app --reload --port 8080
```

## 2. UI

```powershell
cd C:\Repos\talktoben.ai-public   # GitHub repo: talktoben.ai
$env:NEXT_PUBLIC_API_BASE_URL = "http://localhost:8080"
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000), [http://localhost:3000/?for=example](http://localhost:3000/?for=example), and [http://localhost:3000/roles](http://localhost:3000/roles). `/roles` posts a public job URL to `POST /api/role-overlays` and then opens `/?for=` for the saved overlay.

## Chat (PowerShell tip)

Avoid UTF-8 BOM on the JSON body:

```powershell
$path = "$env:TEMP\ttb-chat.json"
[System.IO.File]::WriteAllText($path, '{"messages":[{"role":"user","content":"What have you built recently?"}]}')
curl.exe -N -X POST http://localhost:8080/api/chat -H "Content-Type: application/json" --data-binary "@$path"
```

Role overlay (same BOM tip):

```powershell
$path = "$env:TEMP\ttb-role.json"
[System.IO.File]::WriteAllText($path, '{"url":"https://example.com/jobs/1"}')
curl.exe -N -X POST http://localhost:8080/api/role-overlays -H "Content-Type: application/json" --data-binary "@$path"
```

## Architecture (laptop)

```text
Browser :3000  ──SSE/JSON──►  API :8080  ──reads──►  talktoben-knowledge (disk)
                     ▲
                     └── contract: talktoben-openapi
```
