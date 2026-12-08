# Changelog

## 0.1.0 (2026-12-08)

- First release: a forwarding client for the hosted com.fedlin/fedlin-mcp-server MCP server (v1.1.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `scan_post_quantum`, `scan_domain_trust`, `scan_security_headers`, `get_agent_exposure_scanner` — the full captured surface, 4 of 4 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `trustprobe error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
