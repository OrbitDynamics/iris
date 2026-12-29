<p align="center">
  <img src="assets/banner.png" alt="iris — one endpoint. every MCP server." width="100%">
</p>

<h1 align="center">iris</h1>

<p align="center"><em>One endpoint. Every MCP server. Written in <a href="https://blood-lang.org">Blood</a>.</em></p>

<p align="center"><a href="https://orbitdynamics.github.io/iris/"><b>Website</b></a> · <a href="#quickstart">Quickstart</a> · <a href="docs/benchmarks.md">Benchmarks</a></p>

<p align="center">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-f43f5e"></a>
  <img alt="Blood 0.0.26" src="https://img.shields.io/badge/Blood-0.0.26-f43f5e">
  <img alt="binary ~1.2 MB" src="https://img.shields.io/badge/binary-~1.2%20MB-f43f5e">
  <img alt="RSS ~3 MB" src="https://img.shields.io/badge/RSS-~3%20MB-f43f5e">
</p>

Iris is a small **MCP host**: it spawns your stdio MCP servers and serves every tool they expose behind a single HTTP endpoint. Instead of every agent client spawning its own copy of every server, one tiny Blood binary owns the child processes and answers `POST /mcp` for all of them.

- **~1.2 MB** native binary, **~2–3 MB** RSS.
- **Zero runtime dependencies.** One process, one config file.
- **stdio → HTTP**, in Blood, with no `unsafe`.

```
   stdio · server A ──╮
   stdio · server B ──┼──▶  iris  ──▶  POST /mcp  (Streamable HTTP · JSON-RPC)
   stdio · … ─────────╯
```

## Why

A single MCP client handles a stdio server fine. The problem starts when you run *many* clients or profiles: each one spawns its own copy of every server, and the memory adds up.

On a real setup — three stdio MCP servers and several client profiles — the MCP stack measured **~30 processes and ~1 GB**. Pointing every client at one Iris instance brought it to **8 processes and ~500 MB**, with Iris itself the smallest process in the list:

| | Before | After |
|---|---|---|
| Processes | ~30 | 8 |
| RSS (whole MCP stack) | ~1 GB | ~500 MB |
| Host process | — | **~3 MB** (~1.2 MB binary) |
| Tools exposed | scattered | every tool, one endpoint |

What's left is mostly the Node backends themselves (three of them, ~60–70 MB each). The point of Iris is to stop multiplying *those*, and to stop multiplying wrappers.

See [`docs/benchmarks.md`](docs/benchmarks.md) for the measurement method and caveats.

## Quickstart

Prebuilt binary: **[Releases](https://github.com/OrbitDynamics/iris/releases/latest)**. Or build from source with **Blood 0.0.26** (Clang 16+, Linux x86-64-v3 or arm64) — see the [Blood install guide](https://github.com/anomalyco/blood).

```sh
blood pkg lock
blood build            # -> ./iris  (~1.2 MB)
cp iris.example.json iris.json
./iris                 # iris on http://127.0.0.1:8796/mcp
```

`iris` listens on `127.0.0.1:8796` by default:

- `POST /mcp` — MCP over HTTP (JSON-RPC 2.0).
- `GET /health` — `{"status":"ok"}`.

### Configure the backends

`iris.json` — or pass another path on the command line: `./iris /path/to/iris.json`.

```json
{
  "port": 8796,
  "bind": "loopback",
  "backends": [
    { "name": "time", "argv": ["uvx", "mcp-server-time"] },
    { "name": "filesystem", "argv": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/tmp"], "cwd": "/tmp" }
  ]
}
```

| Field | Meaning |
|---|---|
| `backends[].name` | Backend label (for your own reference; tool names come from the servers) |
| `backends[].argv` | Command to run. The server must speak MCP over stdio. |
| `backends[].cwd` | Optional working directory for the command. |
| `backends[].env` | Optional array of `"KEY=VALUE"` strings. They are prepended to the command through `/usr/bin/env`. |
| `port` | Optional, default `8796`. |
| `bind` | Optional: `"loopback"` (default, `127.0.0.1`) or `"any"` (`0.0.0.0`). |
| `timeout_ms` | Optional, default `30000`. If a tool call exceeds it, or the backend dies, that backend is restarted and the call returns an error. |
| `audit_log` | Optional path. Appends one line per `tools/call`: `owner=<token> tool=<name> status=ok|denied|unknown|error`. No rotation. |
| `token` | Optional. When set, every `/mcp` request must send an `Authorization: Bearer` header whose value is that token. `/health` stays open. |
| `tokens` | Optional array of `{"token": "...", "allow": ["tv_*", ...], "deny": ["..."], "rpm": 60}`. Each token only sees and calls the tools its patterns match (empty `allow` = all; `deny` wins). `rpm` caps requests per minute for that token (fixed 60 s window; over the cap answers `429` with `Retry-After: 60`). |

The backends are started lazily on the first request (with the same timeout for the handshake), then kept alive. A tool name is routed back to the backend that declared it. If a backend stops answering or disappears, Iris restarts it and fails that one call.

### Tenants

One token per client, with only the tools it needs:

```json
{
 "tokens": [
  { "token": "tv-secret", "allow": ["tv_*"] },
  { "token": "guest-secret", "allow": ["*"], "deny": ["echo", "house_*"] }
 ],
 "backends": [ { "name": "any", "argv": ["..."] } ]
}
```

Patterns are exact names or prefixes ending in `*`. `allow` empty means all tools; `deny` wins over `allow`. `tools/list` returns only what the token may call, and `tools/call` on anything else answers the same `unknown tool` error as a missing one. Sessions opened with a token belong to it (another token using that `Mcp-Session-Id` gets `404`). The plain `token` field still works and grants full access. A tenant may also set `"rpm": 60` to cap its requests per minute (fixed 60 s window); over the cap Iris answers `429` with `Retry-After: 60`.

### Point a client at it

Any MCP client that accepts a Streamable HTTP URL:

```yaml
# any Streamable HTTP MCP client, in YAML form
mcp_servers:
  iris:
    url: http://127.0.0.1:8796/mcp
```

```sh
curl -s http://127.0.0.1:8796/mcp -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## What it speaks

`initialize`, `notifications/initialized`, `ping`, `tools/list`, and `tools/call`. Something like:

```
POST /mcp   {"jsonrpc":"2.0","id":7,"method":"tools/call",
             "params":{"name":"echo","arguments":{"text":"hi"}}}
```

is routed to the backend that owns `echo`, and its JSON-RPC response comes back as `application/json`.

Run it as a user service: see [`deploy/iris.service`](deploy/iris.service).

## Limitations (alpha)

Iris is deliberately small and honest about what it does not do yet:

- **Sessions in memory.** `initialize` answers with an `Mcp-Session-Id`; later requests may echo it (unknown ids get `404`), and `DELETE /mcp` closes it. Sessions are not persisted: after a restart clients re-initialize. `GET /mcp` (server-initiated stream) returns `405`; `POST` replies are JSON, or a single SSE `message` event when the client accepts only `text/event-stream`.
- **Per-backend queueing.** Calls to the same backend run one at a time over its stdio stream; different backends run in parallel on a small worker pool, so a slow tool does not block `tools/list` or other backends. A hung backend is killed after `timeout_ms` and restarted.
- **No tool-name collision handling.** Backends' tool names are passed through as-is.
- **Tokens with a per-minute cap and a plain-text audit file.** Auth is a shared `token` (full access) and/or `tokens` entries with per-token `allow`/`deny` patterns and an optional `rpm` cap (fixed 60 s window). `audit_log` appends one line per `tools/call` (no rotation, no timestamps); there is no per-tool cost model, and tokens compare as plain strings. `"bind": "any"` with no tokens at all exposes every tool to your network.
- **Pre-alpha Blood.** Pin the toolchain (0.0.26). Built on glibc 2.35+; rebuild on older distros or set `BLOOD_CPU=generic` for CPUs without AVX2.

## Roadmap

- Backend supervision (restart on exit) and health reporting.
- Request-body limits.
- Rewrite the hot parts of our own MCP servers in Blood (that's where the next 200 MB are).

## License

MIT — see [LICENSE](LICENSE).

<p align="center"><img src="assets/logo.png" alt="iris" width="120"></p>
