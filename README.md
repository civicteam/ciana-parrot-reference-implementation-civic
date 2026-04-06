# CianaParrot + Civic MCP Gateway — Reference Implementation

A reference implementation showing how to connect [CianaParrot](https://github.com/emanueleielo/ciana-parrot) to **Google Calendar** and **Gmail** through the [Civic MCP Gateway](https://docs.civic.com).

Civic Hub sits between CianaParrot and Google's APIs, handling OAuth, token refresh, guardrails, audit logging, and instant revocation — all server-side. No Google credentials are stored in this project.

## Architecture

```
┌──────────────┐    Streamable HTTP    ┌────────────┐    OAuth    ┌──────────────────┐
│ CianaParrot  │ ───────────────────▶  │  Civic Hub │ ─────────▶ │ Google Calendar  │
│ (Docker)     │   MCP protocol        │  (Gateway) │            │ Gmail            │
└──────────────┘                       └────────────┘            └──────────────────┘
```

## Prerequisites

- Docker & Docker Compose
- An [Anthropic API key](https://console.anthropic.com)
- A [Civic account](https://app.civic.com) with a configured toolkit
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))

## Setup

### 1. Configure Civic

1. Sign in at [app.civic.com](https://app.civic.com)
2. Create or select a toolkit (profile)
3. Add the **Gmail** and **Google Calendar** MCP servers to your toolkit
4. Go to **Install → MCP URL** and click **Generate a Civic token**
5. Copy both the MCP URL and the token

### 2. Clone and configure

```bash
git clone https://github.com/nicktiscivic/ciana-parrot-reference-implementation-civic.git
cd ciana-parrot-reference-implementation-civic

cp .env.example .env
```

Edit `.env` with your values:

```bash
ANTHROPIC_API_KEY=sk-ant-...
CIVIC_URL="https://app.civic.com/hub/mcp?profile=your-toolkit&lock=true"
CIVIC_TOKEN=your-civic-token
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
```

> **Important:** Wrap `CIVIC_URL` in double quotes — it contains `&` characters that bash interprets otherwise.

### 3. Run

```bash
docker compose up --build
```

### 4. Authorize Google access

The first time you ask CianaParrot to access Calendar or Gmail, Civic will send you an OAuth approval link. Open it in your browser to authorize. Access persists for 30 days.

## Example prompts

Once running, message your Telegram bot:

```
What events do I have this week?
```

```
Summarize my unread emails from today
```

```
Draft a reply to the last email from Alice
```

```
Schedule a meeting with Bob tomorrow at 2pm titled "Project sync"
```

## Configuration

All Civic MCP configuration lives in `config.yaml` under `mcp_servers`:

```yaml
mcp_servers:
  civic:
    transport: "streamable_http"
    url: "${CIVIC_URL}"
    headers:
      Authorization: "Bearer ${CIVIC_TOKEN}"
    timeout: 180
```

### Security controls (no code changes needed)

Configure these at [app.civic.com](https://app.civic.com):

- **Guardrails** — Block destructive tools (e.g., `delete_event`, `delete_gmail_filter`)
- **Revocation** — Instantly revoke Calendar or Gmail access
- **Audit logs** — Query what the agent did via Civic Chat

### Recommended guardrails

| Server           | Recommended blocks                              |
| ---------------- | ----------------------------------------------- |
| Google Calendar  | `delete_event`, `modify_event` (attendee edits) |
| Gmail            | `delete_gmail_filter`, `create_gmail_filter`     |

## Project structure

```
.
├── config.yaml          # CianaParrot config with Civic MCP gateway
├── docker-compose.yml   # Single-service Docker Compose
├── Dockerfile           # Python 3.13 container
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variable template
├── .gitignore
└── README.md
```

## Troubleshooting

| Problem | Fix |
| --- | --- |
| No tools returned | Ensure `CIVIC_URL` includes `?profile=your-toolkit` |
| OAuth link not appearing | Add Gmail/Calendar servers to your toolkit at app.civic.com |
| Token expired | Generate a new token at app.civic.com → Install → MCP URL (30-day expiry) |
| Transport error | Civic uses **Streamable HTTP** — not stdio or plain SSE |

## Resources

- [CianaParrot docs](https://docs.cianaparrot.dev)
- [Civic docs](https://docs.civic.com)
- [Civic MCP integration guide](https://docs.civic.com/civic/quickstart)
- [Civic credential setup](https://docs.civic.com/civic/quickstart/credentials)

## License

MIT
