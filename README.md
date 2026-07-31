# Click-a-thon Agent

Agentic AI analytics solution for the **ClickHouse Click-a-thon 2026**, targeting the Spot Award.

## Architecture

- **Database:** ClickHouse (`http://127.0.0.1:8123`) — primary store. Aggressive SQL (Lateral Joins, AggregatingMergeTree) over moving data into app memory.
- **Agent loop:** pi harness (`@clickhouse/mcp-server` for direct schema/query access).
- **Observability:** Langfuse (`http://127.0.0.1:3000`) traces all LLM calls.
- **UI:** LibreChat (`http://127.0.0.1:3080`).
- **ClickStack:** (`http://127.0.0.1:8080/mcp`) managed observability MCP.

## Repo layout

```
AGENTS.md        # sprint constraints + behavior rules
.mcp.json        # MCP servers (clickhouse, clickstack)
.pi/             # pi harness config + skills
README.md
```

Infra (ClickHouse / Langfuse / LibreChat / ClickStack) lives in a separate repo.

## Setup

1. Bring up infra (see infra repo): ClickHouse, Langfuse, LibreChat, ClickStack.
2. Fill ClickStack bearer token in `.mcp.json`:

   ```json
   "Authorization": "Bearer <YOUR_CLICKSTACK_TOKEN>"
   ```

3. Run pi in this repo.

## Skills

Domain skills live in `.pi/skills/` — ClickHouse best practices (31 rules), architecture advisor, chDB (sql + datastore), Node.js client (coding / rowbinary / troubleshooting), ClickStack OTel, infra (ClickHouse + Postgres), plus dev skills (tdd, code-review, diagnosing-bugs, prototype, etc.).

## Model

Default: `z-ai/glm-5.2` via OpenRouter. Override per-run as needed.

## Status

Sprint in progress.
