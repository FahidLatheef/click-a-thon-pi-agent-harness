# Hackathon: ClickHouse Click-a-thon 2026
**Goal:** Build a production-ready Agentic AI analytics solution targeting the Spot Award.

## Core Architecture Constraints
1. **ClickHouse First:** ClickHouse (`http://127.0.0.1:8123`) is the primary database. Write aggressive, optimized ClickHouse SQL (Lateral Joins, AggregatingMergeTree) instead of moving data into Python/Node for processing.
2. **MCP Access:** You have direct access to ClickHouse via the `clickhouse-local` MCP server. Use it to verify schemas, test queries, and analyze execution plans before writing application code.
3. **Observability:** All LLM calls must be traced via Langfuse (`http://127.0.0.1:3000`).
4. **UI:** The front-end must integrate with LibreChat (`http://127.0.0.1:3080`).

**Behavior Rule:** We are in a 24-hour sprint. Favor working prototypes over perfectly abstracted architecture.
