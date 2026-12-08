# geminireset-mcp

Free, read-only MCP server for **GeminiReset** (https://www.geminireset.net/) — an independent tracker for Gemini quota resets with a verified, source-linked timeline of 19 platform-wide reset events since May 2026.

- **Endpoint:** `https://www.geminireset.net/mcp` (Streamable HTTP, protocol `2025-06-18`)
- **Auth:** none. No API key, no sign-up.
- **Read-only:** the server exposes only query tools; it never writes anywhere.

## Tools

| Tool | Input | Returns |
| --- | --- | --- |
| `get_reset_status` | — | Ledger counts, interval statistics (P25/P50/P75), last verified reset, freshness flags (same data as `/api/v1/status.json`) |
| `get_reset_history` | `limit` (1–50, default 10) | Verified reset events, newest first, each with UTC instant, scope, author and source URL (same data as `/api/v1/events.json`) |
| `get_reset_forecast` | — | Published interval estimate and window dates plus live/backtest hit-rate summaries (same data as `/api/v1/forecast.json`) |

## Connect

### Claude Desktop / any client with `mcpServers` config

```json
{
  "mcpServers": {
    "geminireset": {
      "url": "https://www.geminireset.net/mcp"
    }
  }
}
```

### curl (raw JSON-RPC)

```bash
# initialize
curl -s -X POST https://www.geminireset.net/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"demo","version":"1.0"}}}'

# tools/list — repeat the POST with the Mcp-Session-Id response header
curl -s -X POST https://www.geminireset.net/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

# call a tool
curl -s -X POST https://www.geminireset.net/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"get_reset_status","arguments":{}}}'
```

### Plain JSON API (no MCP needed)

- `https://www.geminireset.net/api/v1/status.json`
- `https://www.geminireset.net/api/v1/events.json`
- `https://www.geminireset.net/api/v1/forecast.json`
- OpenAPI 3.1: `https://www.geminireset.net/openapi.json`

## What the data is

GeminiReset tracks platform-wide Gemini/Antigravity quota resets. Every event carries the verbatim announcement text, the author handle, the UTC instant and a link to the original public post. 19 verified resets recorded between 2026-05-21 and 2026-12-05. The countdowns and interval estimates on the site are labeled estimates, not official Google times — Google publishes no global reset clock.

Full methodology: https://www.geminireset.net/methodology/

## Data source and attribution

All data comes from [GeminiReset](https://www.geminireset.net/). If you build on this server, attribute the data to GeminiReset (https://www.geminireset.net/). Machine-readable attribution: [llms.txt](https://www.geminireset.net/llms.txt).

This repository is not affiliated with Google. Gemini is a trademark of Google LLC.

## License

MIT — see [LICENSE](LICENSE).
