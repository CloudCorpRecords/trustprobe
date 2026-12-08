# trustprobe

Domain trust scans: post-quantum TLS, DNS/email authentication and security headers. trustprobe is a local forwarding client for the hosted MCP service at mcp.fedlin.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`scan_post_quantum`** — Check whether a domain's TLS is using post-quantum (hybrid ML-KEM) key exchange. Required: `domain`.
- **`scan_domain_trust`** — Audit a domain's DNS, TLS, certificates, and email authentication (SPF/DKIM/DMARC/DNSSEC). Required: `domain`.
- **`scan_security_headers`** — Grade a domain's HTTP security headers (HSTS, CSP, and more). Required: `domain`.
- **`get_agent_exposure_scanner`** — Get the free FEDLIN Agent Exposure Scanner: a local, read-only tool that finds where AI agents on your machine can reach sensitive data (health and personal identifiers) and secrets.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/trustprobe mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "trustprobe": {
      "command": "npx",
      "args": ["-y", "@reneturcios/trustprobe", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/trustprobe
docker run --rm ghcr.io/cloudcorprecords/trustprobe scan_post_quantum '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
trustprobe scan_post_quantum '{"domain":"example.com"}'
trustprobe scan_domain_trust '{"domain":"example.com"}'
trustprobe --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `TRUSTPROBE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.fedlin.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so trustprobe sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `trustprobe error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
