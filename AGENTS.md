# Notes for coding agents

- Toolchain: **Blood 0.0.26** (`blood --version`). The language is pre-alpha and syntax moves between releases; do not bump it without reading `blood guide upgrading`.
- Layout: all code is in `main.blood`; `package.blood` holds deps, `caps` and `grants`.
- Inner loop: `blood check`, `blood test` (3 unit tests on the JSON-RPC helpers), `blood build` (binary `iris`).
- `iris.json` is read from the working directory; `iris.example.json` is the template. `name` is informational; `argv` is the backend command (must speak MCP over stdio).
- Protocol: stateless JSON-RPC 2.0 on `POST /mcp`; `GET /health` for probes. `initialize`, `notifications/initialized`, `ping`, `tools/list`, `tools/call`.
- `Session`-less on purpose: each HTTP request is handled independently. Adding `Mcp-Session-Id` / SSE changes the contract; update the README limitations table.
- Linear types: backends own a `std.sys.IoChild`; the state is a `Shared<Mutex<State>>` passed into the layer as a parameter and released in `main` via `Shared.release_mutex_with` → `Vec.drain_with` → `IoChild.abort`. Don't drop children.
- `scan_id` matches the **last** `"id":` in a JSON-RPC line on purpose: tool `inputSchema`s can contain an `"id"` field of their own.
- The server binds `127.0.0.1:8796`; changing port or bind address is a breaking change for clients.
