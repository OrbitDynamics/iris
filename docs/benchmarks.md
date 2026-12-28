# Benchmarks

Measured in **December 2026** on the machine where Iris runs. One snapshot, idle-ish; RSS sums fluctuate by roughly ±10 %.

## Setup

| | |
|---|---|
| Host | a single Linux x86-64 machine |
| Client | an agent runtime with several client profiles sharing the same three stdio MCP servers |
| Backends | 3 MCP servers over stdio (Node.js) |
| Also present | one stdio↔HTTP wrapper for a phone app, one Python bridge, one Python audio service |

Iris was built with Blood 0.0.26 / Clang 16 and runs as a systemd user service.

## Results

| Configuration | Processes | RSS, MCP stack | Iris RSS |
|---|---:|---:|---:|
| Before — each profile spawns its own stdio servers, plus HTTP wrappers | ~30 | ~1 GB | — |
| After — all clients point at one Iris (`stdio` backends) | 8 | ~500 MB | **~3 MB** |

What changed: the per-profile copies of the servers disappeared, and the stdio↔HTTP wrappers were replaced by child processes spawned by Iris.

**Most of the remaining memory is not Iris.** It is the backends themselves (each server tens of MB) plus unrelated services. Iris' own cost is a ~1.2 MB binary and ~3 MB of RSS.

Also measured:

- `tools/list` returns every tool from the three backends in ~0 s once the backends are up.
- A cold `/mcp` request triggers backend startup + MCP handshake: ~1–2 s.
- A `tools/call` is forwarded over stdio; the added latency is dominated by the tool itself.

## How it was measured

RSS summed from `ps` (KiB, divided by 1024), filtered by process name:

```sh
ps -eo rss,args \
  | grep -E 'bin/iris|mcp-server|my-mcp-server|my-bridge' \
  | grep -v grep \
  | awk '{s+=$1; n++} END {printf "%d procs %d MB\n", n, s/1024}'
```

Counted in both rows: every process in the stack that exists because of MCP — servers, wrappers, bridges. Not counted: the agent runtimes themselves, databases, unrelated daemons.

The "before" figure includes some churn (the clients restart servers over time); the after figure is stable.

## Reproduce it on your machine

1. Measure your MCP stack (adapt the `grep` list to your servers):

   ```sh
   ps -eo rss,args | grep -E 'supergateway|my-mcp-server' | grep -v grep \
     | awk '{s+=$1; n++} END {printf "%d procs %d MB\n", n, s/1024}'
   ```

2. Move your servers into `iris.json` and point your MCP clients at `http://127.0.0.1:8796/mcp`.
3. Measure again.

The pattern to expect: `iris` costs a couple of MB; the saving is **the copies you no longer spawn** (one per client/profile) plus every wrapper removed.

## Caveats

- One machine, one moment; not a formal benchmark suite.
- RSS sums overcount shared pages slightly.
- The gain depends on how many copies of each server your setup spawns today. With a single client and a single server, Iris adds a process rather than removing any.
- These are Node backends; a backend written in Blood would cut the largest remaining line item. That is the next experiment.
