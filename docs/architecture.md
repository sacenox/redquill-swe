# `redquill-swe` Architecture

`redquill-swe` is a dedicated SWE agent harness written in Blood `v0.0.28`, co-designed for Thinking Machines Lab's Inkling 2 Mini served over an OpenAI-compatible HTTP/SSE endpoint (primary target: `redquill.service` at `http://127.0.0.1:8080/v1`, `Inkling-2-Mini`, `65536` context window).

## Design Goals

1. Beat the `pi` (`@earendil-works/pi-coding-agent`) baseline on the exact same `redquill.service` backend on paired SWE tasks.
2. Preserve KV-cache prefix hits across multi-turn trajectories (static `<1,000`-token system prompt, deterministic sorted tool schemas, fixed per-session `reasoning_effort`, verbatim `reasoning_content` echo within an epoch, epoch-boundary-only observation masking).
3. Counter Inkling 2 Mini's documented debugging failure modes (repetitive reasoning loops, doom loops on repeated failing edits/commands, premature completion without verification).
4. Keep the agent core transport-agnostic so Stage 1 (`run` CLI), Stage 2 (`acp` JSON-RPC 2.0 server), and Stage 3 (`web` thin WebSocket UI) share one engine.

## Workspace Layout

```text
workspace.blood
crates/
  core/    redquill_swe_core   (caps: [] — pure logic, zero I/O)
  tools/   redquill_swe_tools  (caps: [.Fs, .Process, .Env, .Clock, .Scheduler])
  cli/     redquill_swe        (HTTP/SSE client, AgentLoop, trace logger, CLI)
docs/
  architecture.md
```

### `crates/core` (`redquill_swe_core`, pure `caps: []`)

- `events.blood`: `EditMode`, `RunConfig` (including `reset_kv`, `retry`), `TurnMetrics` (including `attempt`, `context_tokens`, `context_exact`), `RunMetrics`, typed `AgentEvent` union (including `AttemptStart`, `AttemptFailed`), JSONL encoding.
- `hashline.blood`: 2-char hex/base36 content hash over trimmed line bytes, capped `read` formatting (`line:hash|content`), atomic bottom-up batched `hashline` edits (`replace`, `insert_after`, `delete`) with inline `+-5` refreshed anchors on hash mismatch, `str_replace` toggle for `B0`/`B1` ablation against `pi`, and unified diff rendering.
- `spill.blood`: 4-stage output virtualization (ANSI-stripped head 40 + tail 80 lines capped at ~10 KB with spill log reference).
- `protocol.blood`: Static `<1,000`-token system prompt (no prompt-induced waste), static canonical JSON schemas for the 6 ACI tools, verbatim `reasoning_content` message history, native `is_error: true` tool error signaling, OpenAI request JSON encoding, and incremental SSE stream parsing (`delta.reasoning_content` / `delta.reasoning`, `delta.content`, `delta.tool_calls`, `usage`, `timings`, `finish_reason`).
- `guards.blood`:
  - `ThinkingGovernor`: streaming per-turn thinking cap + hardened repetition detector (`>= 4,000`-char floor, 10-gram `>= 5x` and 48-byte suffix check ignoring backticked/quoted code spans).
  - `DoomLoopDetector`: tracks failing `(tool, target, error_fingerprint)` and triggers strategy-pivot guidance at 3x repeats.
  - `CompletionGate`: intercepts the first finish attempt after edits if no verification command ran afterward.
  - `TerminationWatermark` (`arXiv:2611.14960`): records a verified-green workspace diff fingerprint when verification passes after edits; emits `termination_watermark` nudging to review `git diff --stat` and finish concisely after `>= 2` consecutive turns of post-green churn, and flags regressions when subsequent edits break previously passing verification.
  - `ContextTokenCount` + `render_context_for_tokenize` + `mask_epoch_observations`: epoch-boundary masking at `65%` of `max_ctx` (driven by exact `/v1/tokenize` counts with automatic `chars / 4` fallback) into compact `[masked: ...]` stubs with spill paths preserved.
  - `build_retry_post_mortem`: produces concise `<= 150`-token failure summaries for `FailFast-RestartSmart` retries.

### `crates/tools` (`redquill_swe_tools`)

Lean static 6-tool ACI surface:

1. `read(path, start_line?, end_line?)` — `line:hash|` anchors, capped at 250 lines with total-line metadata.
2. `edit(path, edits[])` — batched atomic bottom-up `hashline` edits (or `str_replace` under `--edit-mode str_replace`), returning unified diff + inline syntax/parse diagnostics, or refreshed `+-5` hashed anchors on mismatch.
3. `write(path, content)` — atomic file write + post-write syntax diagnostics.
4. `search(pattern, path?, glob?)` — deterministic search (`rg` with Blood `walk`/`regex` fallback) returning capped matches with `line:hash|` anchors.
5. `outline(path?)` — `.gitignore`-aware directory tree or symbol outline.
6. `bash(command, timeout_sec?)` — persistent `cwd` tracking, strict timeout, ANSI stripping (`ansi`), 4-stage virtualization, and full raw spillover to `.redquill-swe/spill/<turn>_<id>.log`.

Read-only tool calls (`read`, `search`, `outline`) and `edit` calls targeting distinct normalized file paths execute concurrently via `std.tasks`; same-file `edit` calls, `write`, and `bash` execute sequentially in tool-call order.

### `crates/cli` (`redquill_swe`)

- `http_client.blood`: Streaming OpenAI-compatible HTTP/1.1 + SSE client over `std.sys.Net` with incremental chunk parsing, cooperative cancellation, mid-stream abort when `ThinkingGovernor` trips, exact `POST {base_url}/tokenize` token counting (`404`/`405` -> fallback), and `POST {base_url}/kv/reset` (`404`/`405` ignored cleanly).
- `workspace.blood`: Workspace git diff / edited-files FNV-1a fingerprinting for `TerminationWatermark` and clean-worktree verification + rollback (`git reset --hard` + `git clean -fd -e .redquill-swe`) for `FailFast-RestartSmart` retries.
- `agent.blood`: Transport-agnostic multi-turn `AgentSession` + `AgentLoop` preserving conversation history, `ToolContext`, control guards (`ThinkingGovernor`, `DoomLoopDetector`, `CompletionGate`, `TerminationWatermark`), exact `/v1/tokenize` context budgeting, and KV-cache prefix across prompts, plus `--reset-kv` and `FailFast-RestartSmart` (`--retry N`) orchestration with workspace rollback, concise post-mortems, `/v1/kv/reset`, and seed bumping (`seed + k`).
- `acp.blood`: ACP v1 + v2 Preview JSON-RPC 2.0 server over `stdin`/`stdout` (`initialize`, `session/new`, `session/resume`, `session/load`, `session/set_mode`, `session/set_model`, `session/set_config_option` with `speed` -> `reasoning_effort`, `session/set_title`, `session/prompt`, `session/cancel`, `session/close`, and `session/request_permission`).
- `web.blood` & `web_ui.blood`: Single-binary local HTTP/1.1 + SSE cockpit server (`GET /`, `GET /api/health`, `GET/POST /api/sessions`, `GET/PATCH /api/sessions/:id`, `POST /api/sessions/:id/prompt`, `POST /api/sessions/:id/cancel`) with embedded zero-dependency dark/light vanilla HTML/CSS/JS UI showing live KV-cache hit % and exact/estimated context gauges.
- `trace.blood`: Structured per-turn and per-run trace persistence (`.redquill-swe/traces/<run_id>.jsonl` and SQLite database `.redquill-swe/traces/traces.db` via `bsqlite`) recording `attempt` / `attempts`, `context_tokens`, `context_exact`, `cached_tokens`, `prompt_tokens`, `completion_tokens`, `prefill_ms`, `decode_ms`, `edit_ok`, `edit_fail`, `tool_errors`, and outcome.
- `main.blood`: `redquill-swe {run,acp,web}` CLI entrypoint (`--base-url`, `--model`, `--effort`, `--temp`, `--seed`, `--max-turns`, `--max-ctx`, `--edit-mode`, `--json`, `--reset-kv`, `--retry`, `--auto-approve`, `--host`, `--port`, `--cwd`).

## Roadmap & A/B Ablation Ladder

- **Stage 0 & 1 (Complete):** Workspace scaffold, pure core, 6-tool ACI, KV-cache epoch loop, control guards, structured traces, and `redquill-swe run` headless CLI.
- **Stage 2 (Complete):** `redquill-swe acp` speaking ACP v1 + v2 Preview over `stdio` JSON-RPC 2.0 and `redquill-swe web` single-binary local HTTP/SSE developer cockpit UI, both sharing `AgentSession` and the typed `AgentEvent` stream.
- **Stage 2b (Complete):** Exact `POST /v1/tokenize` context budgeting (with `404`/`405` fallback to `chars / 4`, `65%` epoch compaction trigger, and Web UI exact context gauge), `--reset-kv` (`POST /v1/kv/reset`), `TerminationWatermark` (`arXiv:2611.14960`) verified-state churn/regression guard, and `FailFast-RestartSmart` (`--retry N`) clean-worktree rollback + post-mortem retry loop with attempt-aware JSONL + SQLite traces.
- **Stage 3b (Complete):** Trace-driven fixes from Stage 3a live `pi` A/B evals: `[read, edit, search, outline, write, bash]` tool schema order (`bash` last) + mode-accurate descriptions + concise tool-routing rules, hardened `ThinkingGovernor` (`>= 4,000`-char floor, 10-gram `>= 5x` ignoring quoted/backticked spans, partial `TurnMetrics` preservation + loop-breaking nudge on abort), and parallel distinct-file `edit` batch execution.

Benchmark ladder against `pi` (`A0`) on matched `redquill.service` runs:

- `A0`: `pi` baseline
- `B0`: `redquill-swe` minimal parity (`--edit-mode str_replace`) + verbatim thinking KV preservation
- `B1`: `B0` + `hashline` edits + output virtualization/spillover
- `B2`: `B1` + `search`/`outline` + post-edit syntax diagnostics
- `B3`: `B2` + epoch masking + thinking/doom-loop governors + pre-completion gate
- `B4`: `B3` + `redquill` native hooks (`<|content_tool_error|>`, trigger grammar, zero-RoPE Full-KV `drop`)
