# Kie.ai Official MCP Server & CLI (`@kie-ai/mcp-server`)

[![Kie-AI/mcp-server MCP server](https://glama.ai/mcp/servers/Kie-AI/mcp-server/badges/score.svg)](https://glama.ai/mcp/servers/Kie-AI/mcp-server)

Zero-dependency Node.js 18+ `stdio` Model Context Protocol (MCP) server (`protocolVersion: "2024-11-05"`) and command-line interface for [Kie.ai](https://kie.ai/cli). Give Claude Code, Claude Desktop, Cursor, Windsurf, and Cline direct tool access to **200+ video, image, music, speech, and chat models** under one `KIE_API_KEY`—with conservative pre-flight `maxCredits` catalog checks and non-blocking short-polling.

---

## 1. Quick-Start Installation

### Option A: `npx` Setup (Claude Desktop / Claude Code / Cursor)

```json
{
  "mcpServers": {
    "kie": {
      "command": "npx",
      "args": ["-y", "@kie-ai/mcp-server", "mcp"],
      "env": {
        "KIE_API_KEY": "your_kie_api_key",
        "KIE_MAX_CREDITS": "50"
      }
    }
  }
}
```

### Option B: Direct Single-File Script (Zero `node_modules`, Auditable Source)

```bash
mkdir -p ~/.kie && curl -fsSL https://kie.ai/cli/kie-cli.mjs -o ~/.kie/kie-cli.mjs
```

Add to `~/.claude.json`, `claude_desktop_config.json`, or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "kie": {
      "command": "node",
      "args": ["/Users/YOUR_USER/.kie/kie-cli.mjs", "mcp"],
      "env": {
        "KIE_API_KEY": "your_kie_api_key",
        "KIE_OUTPUT_DIR": "./assets/generated"
      }
    }
  }
}
```

Create an API key at [https://kie.ai/api-key](https://kie.ai/api-key).

---

## 2. Exposed MCP Tools

| Tool Name | Required Args | Optional Args | Behavior & Safety Guardrails |
|---|---|---|---|
| `kie_list_models` | *(none)* | `task`, `provider`, `q` | Queries live active models on `api.kie.ai` (e.g., `task: "Text to Video"`, `provider: "Suno"`, `q: "kling"`). |
| `kie_model_spec` | `model` | *(none)* | Fetches the exact OpenAPI JSON schema (`/api/v1/models/<id>/schema`) or Markdown parameter spec so agents never hallucinate field names. |
| `kie_pricing` | *(none)* | `keyword` | Queries live catalog credit and USD unit prices. |
| `kie_credit_balance` | *(none)* | *(none)* | Returns remaining account credits on `KIE_API_KEY` (`/api/v1/chat/credit`). |
| `kie_submit_task` | `model`, `input` | `maxCredits`, `waitSeconds` (`0–20`, default `15`), `outPath` | Runs pre-flight conservative catalog upper-bound check (`maxCredits` / `KIE_MAX_CREDITS`), dispatches `POST /api/v1/jobs/createTask`, and short-polls up to 20s without blocking MCP `ping` frames. Fast images return immediately; longer video renders return `{ taskId, state: "generating" }` to avoid client timeout retries. |
| `kie_task_status` | `taskId` | `waitSeconds` (`0–20`, default `15`), `outPath` | Polls `GET /api/v1/jobs/recordInfo?taskId=...` and writes finished media strictly inside `KIE_OUTPUT_DIR` (blocks `..` traversal, symlink escapes, and existing-file overwrites via `wx` flag). |

---

## 3. CLI Subcommands

The same `bin/kie-cli.mjs` binary works directly from any terminal or CI pipeline:

```bash
node bin/kie-cli.mjs list [--task "Text to Image"] [--provider Google] [--q veo] [--json]
node bin/kie-cli.mjs doc <model_id_or_slug>
node bin/kie-cli.mjs price [keyword] [--json]
node bin/kie-cli.mjs balance [--json]
node bin/kie-cli.mjs run <model_id> --input '{"prompt":"..."}' [--max-credits 20] [--timeout 600] [--out ./out.png]
node bin/kie-cli.mjs status <task_id> [--wait 15] [--out ./out.mp4]
node bin/kie-cli.mjs mcp
```

---

## 4. Environment Variables

| Variable | Required | Description |
|---|---|---|
| `KIE_API_KEY` | Yes (for balance & task submission) | Bearer API key from [https://kie.ai/api-key](https://kie.ai/api-key) |
| `KIE_MAX_CREDITS` | No | Pre-flight per-task catalog credit ceiling; exits with code `3` before sending network requests if exceeded |
| `KIE_OUTPUT_DIR` | No | Workspace directory sandbox for downloaded media outputs (defaults to `process.cwd()`) |
| `KIE_API_BASE` | No | API origin override (defaults to `https://api.kie.ai`) |

---

## 5. Inspect & Test Online on Glama

You can browse all exposed tool schemas, inspect the server's quality score, and test `Kie-AI/mcp-server` online before installing locally:

- **Glama MCP Server Listing**: [https://glama.ai/mcp/servers/Kie-AI/mcp-server](https://glama.ai/mcp/servers/Kie-AI/mcp-server)
- **Online MCP Inspector**: [https://glama.ai/mcp/inspector](https://glama.ai/mcp/inspector)

## License

MIT — see [LICENSE](./LICENSE).