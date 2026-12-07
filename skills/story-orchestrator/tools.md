# Tool mapping

The skills name tools by a general code. This file maps each code to the exact MCP server name in your setup. One mapping for the whole workflow.

Only the orchestrator reads this file. Before it starts an agent that uses tools, it looks up the agent's codes here and passes the exact names in the prompt.
- Exact name is set → pass it to the agent.
- Exact name is empty → ask the user for the exact MCP server name, write it in the table, then start the agent. Never guess a name.

| Code | Used for | Used by | Exact MCP server name |
|---|---|---|---|
| `tracker` | work items, PRs and their links | pr-review | `azure-devops` |
| `knowledge-base` | contracts, code search across repos, wiki | pr-review | |
| `observability` | logs, error patterns, metrics | story-verify, pr-review | |
| `dev-api` | call an endpoint on the dev environment — dev only, never prod | story-verify, pr-review | |
| `dev-db` | read data and schema on the dev environment | story-verify, pr-review | |
| `message-bus` | read topics and messages on the dev environment (Kafka or similar) | story-verify | |
