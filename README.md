<h1><img src="docs/assets/redquill-swe-icon.jpg" alt="redquill-swe icon" width="34" height="34" /> redquill-swe</h1>

Offline software engineering agent and ACP v1.39.1 server for [`sacenox/redquill`](https://github.com/sacenox/redquill) (`Inkling-2-Mini`), written in pure [Blood](https://github.com/anomalyco/blood). One binary provides a headless CLI runner (`run`), an ACP JSON-RPC 2.0 stdio server with a built-in stdio MCP client (`acp`), and a local HTTP/SSE web UI (`web`). There is intentionally no TUI.

![Concept art: mechanical drafting arm drawing a technical blueprint](docs/assets/redquill-swe-concept.jpg)

## Toolset & Execution

`redquill-swe` exposes six built-in tools in default schema order: `read`, `bash`, `edit`, `write`, `search`, and `outline`. In `acp` mode, stdio MCP servers passed by the client (MCP `2024-11-05`) are registered dynamically as `mcp__<server>__<tool>`. Built-in tools can be subsetted with `--tools <csv|all|none>` or disabled with `--disable-builtin-tools` on `run` and `acp`, alongside `--system-prompt-file` and `--append-system-prompt`.

- `edit` supports `--edit-mode hashline` (default, 2-character base36 `line:hash` anchors with atomic bottom-up `replace`, `insert_after`, and `delete`, returning `+-5` refreshed anchors on mismatch) and `--edit-mode str_replace` (`old_str`/`new_str` or batched `edits: [{oldText, newText}]`). Both `edit` and `write` run post-write syntax checks.
- Consecutive read-only calls (`read`, `search`, `outline`) and `edit` calls targeting distinct resolved files execute concurrently via `std.tasks`. Same-file `edit`, `write`, and `bash` calls execute sequentially.
- Inline output from `read` and `bash` is capped at `2,000` lines and `50 KB` (`51,200` bytes). Oversized `bash` output spills to `/tmp/redquill-swe-spill-<pid>-<turn>-<id>.log`. Above `4 KB`, a deterministic `bash` minimizer strips ANSI escapes, normalizes carriage returns, and collapses repetitive pytest pass, build progress, and git progress runs (bypassed when piped to `| cat`).

## Co-Design with `redquill`

The agent loop targets the HTTP/SSE endpoints exposed by `redquill` and falls back on `404`/`405` for standard OpenAI-compatible servers.

- Context accounting calls `POST /v1/tokenize` on the active chat payload (`messages`, `tools`, `reasoning_effort`) and falls back to `chars / 4` (+ `256` tokens per image) when unavailable.
- Mid-context compaction triggers `POST /v1/kv/drop` above `--kv-drop-threshold` (default `0.65`, targeting `<= 0.45`; disable with `--no-kv-drop`). Exact single-span token-ID diffing (`>= 128` dropped tokens, `1,056`-token sliding-window tail margin) evicts context in `shake`-style priority order: superseded `read` outputs, empty `search` outputs, bulky (`> 1,000`-char) tool outputs and `write`/`edit` arguments, and old assistant reasoning. If KV drop is unsupported or context still reaches `70%`, the loop falls back to observation masking.
- Requests send `max_thinking_tokens` (default `6500`, `0` disables) and `thinking_loop_detect: true` (when `> 0`), recording live server `ThinkingLoopDetector` telemetry (`thinking_tokens`, `thinking_capped`, `thinking_loop_closed`, `thinking_loop_reason`) alongside the client-side `ThinkingGovernor` (`--max-thinking-chars`, default `24000`).
- Offline image input (PNG, JPEG, WebP, GIF, BMP up to `16 MiB`, encoded as `data:image/...;base64,...`) works across `run --image <path>` (repeatable), ACP `image` prompt blocks, and the web UI file picker, clipboard paste, and drag-and-drop.

## Guardrails & Traces

- `--effort off|low|medium|high|<float>` (`0.0`, `0.2`, `0.7`, `0.9`, or any float in `0.0..1.0`; default `0.7`) stays fixed for the session so KV-cache prefixes remain valid across turns.
- `--wall-budget-sec N` injects one wrap-up reminder at `80%` of elapsed wall time to leave builds and deliverables clean on disk.
- `--self-review` runs one KV-warm adversarial review pass before concluding after edits (skipped if elapsed time has reached `65%` of `--wall-budget-sec`).
- `workspace_fingerprint` hashes git diff/status/untracked files (or the non-git file tree) around `bash` calls so shell mutations are tracked alongside `edit` and `write`. `CompletionGate` intercepts the first finish attempt without post-edit verification, `TerminationWatermark` flags post-green regressions and nudges to stop after 2 turns of churn, and `LoopGuard` / `DoomLoopDetector` detect consecutive no-op `bash` calls and digit-normalized repeated failures.
- `--retry N` (on a clean git worktree with a `HEAD` commit) rolls back failed attempts, calls `POST /v1/kv/reset`, bumps `--seed` when set, and appends a short post-mortem. Every run writes JSONL events to `.redquill-swe/traces/<run_id>.jsonl` and metrics to `.redquill-swe/traces/traces.db` via `bsqlite`.

## Build & Quickstart

Requires the [Blood](https://github.com/anomalyco/blood) toolchain (`v0.0.28` pinned in `package.lock`), `git`, optionally `rg` (falls back to Blood `walk`/`regex`), and a running `redquill` or OpenAI-compatible server.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check && blood lint && blood test
BLOOD_CPU=native blood build --release --lto thin redquill_swe.main -o redquill-swe
```

Headless CLI run:

```sh
./redquill-swe run "Fix the failing parser test and run the test suite" \
  --base-url http://127.0.0.1:8080/v1 \
  --model Inkling-2-Mini \
  --effort low \
  --edit-mode str_replace \
  --wall-budget-sec 900 \
  --self-review \
  --reset-kv \
  --json
```

ACP v1.39.1 stdio server (advertising `loadSession`, `image`, `embeddedContext`, `list`/`resume`/`close`/`title`, and stdio MCP; sessions persisted under `.redquill-swe/acp-sessions/`):

```sh
./redquill-swe acp \
  --base-url http://127.0.0.1:8080/v1 \
  --model Inkling-2-Mini \
  --effort 0.7 \
  --auto-approve
```

Local HTTP/SSE web UI (default `http://127.0.0.1:8090`):

```sh
./redquill-swe web \
  --host 127.0.0.1 \
  --port 8090 \
  --base-url http://127.0.0.1:8080/v1 \
  --model Inkling-2-Mini \
  --effort 0.7
```

## Evaluation Status

Paired 6-task Terminal-Bench 4.1 subset (`terminal-bench/terminal-bench@4.1.0`, `harbor 0.32.0`, official verifiers, `203` total criteria, `1200s` per-task timeout, `--n-concurrent 1`, `0` infra errors, AMD `gfx1150`):

| Arm | Stack | Pass@1 | Micro Partial | Timeouts | Mean Wall | Tool Calls (Err %) | KV Hit | Prefill / Decode (`tok/s`) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `L0` | `llama.cpp b13838` (Vulkan) + `pi v1.12.0` (`:low`) | `0/6` | `148/203` (`72.9%`) | `3/6` | `1,001.4s` | `52` (`5.8%`) | `85.4%` | `144.6` / `10.9` |
| `R0` | `redquill 67f038d` (HIP) + `pi v1.12.0` (`:low`) | `0/6` | `170/203` (`83.7%`) | `2/6` | `912.8s` | `79` (`3.8%`) | `88.0%` | `469.0` / `16.6` |
| `R1` | `redquill 67f038d` + `redquill-swe 6de7a05` (`0.55`, `hashline`) | `0/6` | `132/203` (`65.0%`) | `5/6` | `1,065.3s` | `121` (`3.3%`) | `94.2%` | `432.3` / `17.2` |
| `R1-W4` | `redquill 2ef3dc0` + `redquill-swe 3676f4b` (`low`, `str_replace`) | `0/6` | `142/203` (`70.0%`) | `3/6` | `858.1s` | `69` (`0.0%`) | `90.6%` | `460.9` / `16.5` |

None of the four arms achieved a full `Pass@1` on these six tasks within `1200s`. `R0` (`redquill` + `pi`) still holds the highest micro partial score (`170/203`). Wave 4 (`R1-W4`) had the lowest mean wall time (`858.1s`), `0/69` tool errors, `3` spills (down from `37` on `R1`), the only non-timeout finish on `wal-recovery-ordering` (`95/97` in `757.8s`), and a live `ThinkingLoopDetector` cut on `cargo-flight-dispatch` (`30/40`). `R1-W4` scored `0/37` on `bun-sourcemap-leak` after removing a built sourcemap during testing and timing out before rebuilding `dist/`; `--wall-budget-sec` and `--self-review` were added in `89cc835` afterward and are not yet included in this table.

## Limitations & Non-Goals

- No TUI; interactive use goes through ACP clients or the local web UI.
- Tuned for local `sacenox/redquill` (`Inkling-2-Mini`) rather than general hosted cloud APIs.
- The ACP MCP client supports `stdio` servers only (`mcpCapabilities.http` and `sse` are `false`).
- `--retry > 1` requires a clean git worktree with at least one commit so failed attempts can roll back cleanly.

## Repository Layout

```text
workspace.blood      Blood workspace root (package.lock pins v0.0.28 first-party packages)
crates/core/         redquill_swe_core  (caps: []; protocol, hashline, spill, guards, events, image)
crates/tools/        redquill_swe_tools (6-tool ACI, syntax checks, parallel batch dispatch)
crates/cli/          redquill_swe       (HTTP/SSE client, AgentLoop, ACP, MCP, Web UI, traces, CLI)
docs/architecture.md Architecture notes, KV-cache epoch design, and ablation ladder
```

## License

No `LICENSE` file is present in this repository yet.
