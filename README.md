<p align="center">
  <img src="assets/banner.png" alt="iris — one endpoint. every MCP server." width="100%">
</p>

<h1 align="center">iris</h1>

<p align="center"><em>One endpoint. Every MCP server. Written in <a href="https://blood-lang.org">Blood</a>.</em></p>

<p align="center"><a href="https://orbitdynamics.github.io/iris/"><b>Website</b></a> · <a href="#quickstart">Quickstart</a> · <a href="docs/benchmarks.md">Benchmarks</a></p>

<p align="center">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-f43f5e"></a>
  <img alt="Blood 0.0.26" src="https://img.shields.io/badge/Blood-0.0.26-f43f5e">
  <img alt="binary ~0.9 MB" src="https://img.shields.io/badge/binary-~0.9%20MB-f43f5e">
  <img alt="RSS ~3 MB" src="https://img.shields.io/badge/RSS-~3%20MB-f43f5e">
</p>

Iris is a small **MCP host**: it spawns your stdio MCP servers and serves every tool they expose behind a single HTTP endpoint. Instead of every agent client spawning its own copy of every server, one tiny Blood binary owns the child processes and answers `POST /mcp` for all of them.

- **~0.9 MB** native binary, **~2–3 MB** RSS.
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
| Host process | — | **~3 MB** (~0.9 MB binary) |
| Tools exposed | scattered | every tool, one endpoint |

What's left is mostly the Node backends themselves (three of them, ~60–70 MB each). The point of Iris is to stop multiplying *those*, and to stop multiplying wrappers.

See [`docs/benchmarks.md`](docs/benchmarks.md) for the measurement method and caveats.

## Quickstart

Prebuilt binary: **[Releases](https://github.com/OrbitDynamics/iris/releases/latest)**. Or build from source with **Blood 0.0.26** (Clang 16+, Linux x86-64-v3 or arm64) — see the [Blood install guide](https://github.com/anomalyco/blood).

```sh
blood pkg lock
blood build            # -> ./iris  (~0.9 MB)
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
| `port` | Optional, default `8796`. |
| `bind` | Optional: `"loopback"` (default, `127.0.0.1`) or `"any"` (`0.0.0.0`). |
| `timeout_ms` | Optional, default `30000`. If a tool call exceeds it, or the backend dies, that backend is restarted and the call returns an error. |

The backends are started lazily on the first request (with the same timeout for the handshake), then kept alive. A tool name is routed back to the backend that declared it. If a backend stops answering or disappears, Iris restarts it and fails that one call.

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

- **Stateless.** Each HTTP request is handled independently; `Mcp-Session-Id` is not implemented, and there is no SSE stream. It works with clients that treat the server as stateless.
- **Serialized calls.** `tools/call` blocks the reactor while the backend works: one slow tool delays the rest. Fine for personal agent stacks, not for heavy concurrency. A backend that hangs is killed after `timeout_ms` (default 30 s) and restarted for the next call.
- **No tool-name collision handling.** Backends' tool names are passed through as-is.
- **No auth.** Loopback by default; `"bind": "any"` exposes every tool to your network without authentication.
- **Pre-alpha Blood.** Pin the toolchain (0.0.26). Built on glibc 2.35+; rebuild on older distros or set `BLOOD_CPU=generic` for CPUs without AVX2.

## Roadmap

- Session support (`Mcp-Session-Id`) and SSE responses.
- Real concurrency (per-backend workers, non-blocking child reads).
- Backend supervision (restart on exit) and health reporting.
- Request-body limits and optional auth for non-loopback binds.
- Rewrite the hot parts of our own MCP servers in Blood (that's where the next 200 MB are).

## License

MIT — see [LICENSE](LICENSE).

<p align="center"><img src="assets/logo.png" alt="iris" width="120"></p>
