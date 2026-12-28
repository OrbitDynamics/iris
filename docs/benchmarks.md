# Benchmarks

Measured **2026-12-28** on the machine where Iris runs. One snapshot, idle-ish; RSS sums fluctuate by roughly ±10 %.

## Setup

| | |
|---|---|
| Host | Ubuntu 22.04, x86-64, 16 vCPU (VM), 8 GB RAM |
| Client | Hermes Agent, 5 profiles configured with the same 3 MCP servers (stdio) |
| Backends | 3 Node.js MCP servers (stdio): `alexa`, `tv`, `house` |
| Also present | one more stdio server behind a `supergateway` for a phone app, one Python bridge (`jarvis-bridge`), one Python server (`elevenlabs-mcp`) |

Iris was built with Blood 0.0.26 / Clang 16 for glibc 2.35 and runs as a systemd user service.

## Results

| Configuration | Processes | RSS, MCP stack | Iris RSS |
|---|---:|---:|---:|
| Before — each profile spawns its own stdio servers, plus `supergateway` wrappers | 27 | 1,008 MB | — |
| After — all clients point at one Iris (`stdio` backends, v0.4.0) | 8 | ~497 MB | **2.7 MB** |

What changed: the 16 per-profile stdio servers (`~452 MB`) disappeared, and three `supergateway` wrappers (`~239 MB`) were replaced by three child processes spawned by Iris (`~200 MB`).

**The remaining ~490 MB is not Iris.** It is dominated by the backends themselves (three Node processes, ~60–70 MB each) plus two unrelated Python services. Iris' own cost is a ~0.9 MB binary and ~2–3 MB of RSS.

Also measured:

- `tools/list` returns **49 tools** (from 3 backends) in ~0 s once the backends are up.
- Cold `/mcp` request triggers backend startup + MCP handshake: ~1.2–1.7 s.
- A `tools/call` is forwarded over stdio; the added latency is dominated by the tool itself.

## How it was measured

RSS summed from `ps` (KiB, divided by 1024), filtered by process name:

```sh
ps -eo rss,args \
  | grep -E 'bin/iris|supergateway|alexa-mcp|tv-mcp|house-mcp|ground-mcp|jarvis-bridge|elevenlabs-mcp' \
  | grep -v grep \
  | awk '{s+=$1; n++} END {printf "%d procs %d MB\n", n, s/1024}'
```

Counted in both rows: every process in the stack that exists because of MCP — servers, wrappers, bridges. Not counted: the agent runtime itself (Hermes), databases, unrelated daemons.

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
