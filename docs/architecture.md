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

- `events.blood`: `EditMode`, `RunConfig` (including `max_thinking_tokens` default `3000`, `max_thinking_chars` default `24000`, `min_kv_drop_tokens` default `128`, `reset_kv`, `retry`, `kv_drop`, `kv_drop_threshold`, `image_paths`), `TurnMetrics` and `RunMetrics` (including `attempt`, `context_tokens`, `context_exact`, `kv_drops_count`, `kv_tokens_dropped`, `kv_drop_ms_total`, `images_attached`), typed `AgentEvent` union (including `ToolStart`, `ImagesAttached`, `AttemptStart`, `AttemptFailed`, `KvDrop`), JSONL encoding (logging image `label`/`mime`/`bytes` metadata only, never raw base64).
- `image.blood`: `ImageAttachment` and `ImageMeta`, pure-Blood RFC 4648 base64 encoder (`encode_base64`) and validator (`validate_base64_bytes`), magic-byte MIME detector (`detect_image_mime` for PNG, JPEG, WebP, GIF, BMP), offline `data:image/...;base64,...` builders and validators (`build_image_data_url`, `validate_image_data_url`, `image_attachment_from_base64`) enforcing a 16 MiB raw byte cap and rejecting remote URLs.
- `hashline.blood`: 2-char hex/base36 content hash over trimmed line bytes, capped `read` formatting (`line:hash|content`), atomic bottom-up batched `hashline` edits (`replace`, `insert_after`, `delete`) with inline `+-5` refreshed anchors on hash mismatch, `str_replace` toggle for `B0`/`B1` ablation against `pi`, and unified diff rendering.
- `spill.blood`: 4-stage output virtualization (ANSI-stripped head 40 + tail 80 lines capped at ~10 KB with spill log reference).
- `protocol.blood`: Static `<1,000`-token system prompt (no prompt-induced waste), static canonical JSON schemas for the 6 ACI tools, verbatim `reasoning_content` message history, multimodal `ChatMessage.User { content, images }` serialized via shared `push_chat_messages_json` (plain string when text-only; OpenAI `content` array of `image_url` + `text` parts when images are attached, emitted byte-identically for both `/v1/chat/completions` and `/v1/tokenize`), optional server-side `"max_thinking_tokens"` soft thinking close in `/v1/chat/completions` (omitted when `0`), native `is_error: true` tool error signaling, `/v1/kv/drop` request/response (`KvDropResult`) codecs, and incremental SSE stream parsing (`delta.reasoning_content` / `delta.reasoning`, `delta.content`, `delta.tool_calls`, `usage`, `timings`, `finish_reason`).
- `guards.blood`:
  - `ThinkingGovernor`: streaming per-turn runaway thinking safety net (`--max-thinking-chars`, default `24,000`, `0` = unlimited, returning `thinking_budget_exceeded`), `thinking_tail_excerpt` / `format_thinking_budget_interrupted` (`~1,200`-byte UTF-8 safe tail preservation on abort), and hardened repetition detector (`>= 4,000`-char floor, 10-gram `>= 5x` and 48-byte suffix check ignoring backticked/quoted code spans).
  - `DoomLoopDetector`: tracks failing `(tool, target, error_fingerprint)` and triggers strategy-pivot guidance at 3x repeats.
  - `LoopGuard` + `is_degenerate_noop_bash`: detects degenerate no-op `bash` calls (empty, `true`, `:`, bare `echo`/`printf` without shell operators), appends a 1-line tool-result hint, and emits a redirect nudge after 2 consecutive no-op calls (resetting on any non-noop tool call).
  - `CompletionGate`: intercepts the first finish attempt after edits if no verification command ran afterward.
  - `TerminationWatermark` (`arXiv:2611.14960`): records a verified-green workspace diff fingerprint when verification passes after edits; emits `termination_watermark` nudging to review `git diff --stat` and finish concisely after `>= 2` consecutive turns of post-green churn, and flags regressions when subsequent edits break previously passing verification.
  - `find_exact_single_span_drop` + `MIN_KV_DROP_TOKENS` (`128`) + `kv_drop_tool_prefix_candidates` + `should_kv_drop` / `below_kv_drop_target` / `above_hard_compaction_watermark`: pure exact single-span deletion solver (`S > 0`, `S + L_suf == M`, `E + 1056 <= N` SWA safety margin) and pure 1–3 line tool prefix candidates (with up to 2 newline-boundary trim retries) for zero-re-prefill `POST /v1/kv/drop` compaction.
  - `ContextTokenCount` + `estimate_message_tokens` + `estimate_context_tokens` (256 fallback tokens/image instead of base64 char count) + `render_context_for_tokenize` + `mask_epoch_observations`: epoch-boundary masking at `65%` of `max_ctx` (or `>= 70%` hard fallback watermark after KV drops) into compact `[masked: ...]` stubs with spill paths preserved.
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

- `http_client.blood`: Streaming OpenAI-compatible HTTP/1.1 + SSE client over `std.sys.Net` with incremental chunk parsing, cooperative cancellation, mid-stream abort when `ThinkingGovernor` trips, truncated-SSE EOF detection (failing with retryable error if EOF arrives without `finish_reason` or `[DONE]`), exact `POST {base_url}/tokenize` token counting & token-ID extraction for both chat payloads (`{"messages","tools","reasoning_effort"}`) and text (`404`/`405` -> fallback), `POST {base_url}/kv/drop` (`200 OK` / `400` reject / `404`/`405` unsupported), and `POST {base_url}/kv/reset` (`404`/`405` ignored cleanly).
- `workspace.blood`: Workspace git diff / edited-files FNV-1a fingerprinting for `TerminationWatermark` and clean-worktree verification + rollback (`git reset --hard` + `git clean -fd -e .redquill-swe`) for `FailFast-RestartSmart` retries.
- `agent.blood`: Transport-agnostic multi-turn `AgentSession` + `AgentLoop` preserving conversation history, `ToolContext`, per-turn transport/truncated-SSE retry loop (up to 3 retries with `500/1500/3000 ms` cancellable backoff; no retries on `4xx` or cancellation), control guards (`ThinkingGovernor` with `thinking_budget` tail-excerpt preservation + 1-turn `thinking_budget_bypass_next` consecutive-abort circuit breaker and `thinking_governor` pivot nudges, `DoomLoopDetector`, `CompletionGate`, `TerminationWatermark`), exact `/v1/tokenize` context budgeting, zero-re-prefill Full-KV `drop` compaction (`POST /v1/kv/drop`: Priority 1 old assistant `reasoning_content` removal, Priority 2 pure-prefix truncation of bulky `>1,000`-char old tool messages with up to 2 newline-boundary trim retries, skipping micro spans `< MIN_KV_DROP_TOKENS` (`128`), target `<= 45%` of `max_ctx`, `400` rollback, `404`/error disable, and `>= 70%` text-masking fallback), and KV-cache prefix across prompts, plus `--reset-kv` and `FailFast-RestartSmart` (`--retry N`) orchestration with workspace rollback, concise post-mortems, `/v1/kv/reset`, and seed bumping (`seed + k`).
- `acp.blood` & `acp_store.blood`: ACP v1.39.1 JSON-RPC 2.0 server over `stdin`/`stdout` with strict schema-compliant framing, pre-init guard (`-32600`), `uint16` `protocolVersion` negotiation, `initialize` advertising `loadSession: true`, `promptCapabilities` (`image: true`, `audio: false`, `embeddedContext: true`), `mcpCapabilities` (`http: false`, `sse: false`), and `sessionCapabilities` (`list`, `resume`, `close`, `title`), `authenticate`, `session/new`, `session/list` (with `cwd` filtering, descending `updatedAt` sort, and cursor pagination), `session/load` (full `AcpReplayItem` replay across restarts), `session/resume`, `session/set_mode`, `session/set_config_option` (`model`, `speed` -> `reasoning_effort`, `edit_mode`), `session/set_title` (plus auto-title `session_info_update` with UTC `updatedAt`), `session/prompt` (validating `text`, base64 `image`, embedded `resource`, and `resource_link` blocks, strict `StopReason` mapping including `max_tokens`/`refusal`/`cancelled`, `ToolStart` `pending -> in_progress -> completed|failed` ordering, session-unique `toolCallId`s, 1-based `ToolCallLocation.line`, and atomic JSON persistence under `.redquill-swe/acp-sessions/`), race-free notification-only `session/cancel` / `$/cancel_request` with mid-batch history repair, `session/close`, and `session/request_permission`.
- `web.blood` & `web_ui.blood`: Single-binary local HTTP/1.1 + SSE cockpit server (`GET /`, `GET /api/health`, `GET/POST /api/sessions`, `GET/PATCH /api/sessions/:id`, `POST /api/sessions/:id/prompt` with optional offline `data:image/...;base64,...` `images[]`, `POST /api/sessions/:id/cancel`) with embedded zero-dependency dark/light vanilla HTML/CSS/JS UI supporting file-picker, clipboard paste, and drag-and-drop image attachments with thumbnail previews and compact transcript image chips alongside live KV-cache hit % and exact/estimated context gauges.
- `trace.blood`: Structured per-turn and per-run trace persistence (`.redquill-swe/traces/<run_id>.jsonl` and SQLite database `.redquill-swe/traces/traces.db` via `bsqlite`) recording `attempt` / `attempts`, `context_tokens`, `context_exact`, `cached_tokens`, `prompt_tokens`, `completion_tokens`, `prefill_ms`, `decode_ms`, `edit_ok`, `edit_fail`, `tool_errors`, `kv_drops_count`, `kv_tokens_dropped`, `kv_drop_ms_total`, `images_attached`, and outcome (storing only image `label`/`mime`/`bytes` metadata, never raw base64).
- `main.blood`: `redquill-swe {run,acp,web}` CLI entrypoint (`--base-url`, `--model`, `--effort`, `--temp`, `--seed`, `--max-turns`, `--max-ctx`, `--max-thinking-tokens`, `--max-thinking-chars`, `--edit-mode`, `--kv-drop-threshold`, `--no-kv-drop`, repeatable `--image`, `--json`, `--reset-kv`, `--retry`, `--auto-approve`, `--host`, `--port`, `--cwd`).

## Roadmap & A/B Ablation Ladder

- **Stage 0 & 1 (Complete):** Workspace scaffold, pure core, 6-tool ACI, KV-cache epoch loop, control guards, structured traces, and `redquill-swe run` headless CLI.
- **Stage 2 (Complete):** `redquill-swe acp` speaking ACP v1 + v2 Preview over `stdio` JSON-RPC 2.0 and `redquill-swe web` single-binary local HTTP/SSE developer cockpit UI, both sharing `AgentSession` and the typed `AgentEvent` stream.
- **Stage 2b (Complete):** Exact `POST /v1/tokenize` context budgeting (with `404`/`405` fallback to `chars / 4`, `65%` epoch compaction trigger, and Web UI exact context gauge), `--reset-kv` (`POST /v1/kv/reset`), `TerminationWatermark` (`arXiv:2611.14960`) verified-state churn/regression guard, and `FailFast-RestartSmart` (`--retry N`) clean-worktree rollback + post-mortem retry loop with attempt-aware JSONL + SQLite traces.
- **Stage 3b (Complete):** Trace-driven fixes from Stage 3a live `pi` A/B evals: `[read, edit, search, outline, write, bash]` tool schema order (`bash` last) + mode-accurate descriptions + concise tool-routing rules, hardened `ThinkingGovernor` (`>= 4,000`-char floor, 10-gram `>= 5x` ignoring quoted/backticked spans, partial `TurnMetrics` preservation + loop-breaking nudge on abort), and parallel distinct-file `edit` batch execution.
- **Stage 3d (Complete):** Zero-RoPE Full-KV `drop` (`POST /v1/kv/drop`) integration for zero-re-prefill epoch compaction against `redquill` (M5b): exact chat-template `POST /v1/tokenize` token-ID diffing (`find_exact_single_span_drop` with `E + 1056 <= N` SWA safety margin), Priority 1 old assistant `reasoning_content` eviction + Priority 2 pure-prefix truncation of bulky `>1,000`-char old tool messages (with up to 2 newline-boundary trim retries), `400` in-memory rollback, `404`/connection-error session disable + `>= 70%` hard-watermark text-masking fallback, `--kv-drop-threshold` / `--no-kv-drop` CLI toggles, and `kv_drop` event + SQLite/JSONL/`--json` metrics (`kv_drops_count`, `kv_tokens_dropped`, `kv_drop_ms_total`).
- **Stage 3e (Complete):** Trace-driven fixes from Stage 3c live A/B evals: calm forward-only `system_prompt` guidance (no revert/redo rule-guilt loops, 1–3 sentence concise finish after tests pass) and `LoopGuard` + `is_degenerate_noop_bash` inertia breaker (appends inline hint on no-op `bash` calls and emits `noop_bash_loop` redirect nudge after 2 consecutive no-ops).
- **Stage 4a (Complete):** Multimodal image input across all three surfaces targeting `redquill.service`'s offline OpenAI `image_url` (`data:image/...;base64,...`) contract: pure-Blood base64 encoder, magic-byte MIME detection (PNG/JPEG/WebP/GIF/BMP, 16 MiB cap), byte-identical multimodal `messages` serialization for `/v1/chat/completions` and `/v1/tokenize` (preserving `redquill` content-hash sentinel KV hits across turns), `256`-token fallback image budgeting, repeatable CLI `run --image <path>` with metadata-only JSONL/SQLite trace logging, ACP `promptCapabilities.image: true` + `"type": "image"` prompt block ingestion, and Web API `images[]` + dark/light cockpit attach/paste/drop UI with thumbnail previews and compact transcript image chips.
- **Stage 4b (Complete):** Server-side soft thinking close (`--max-thinking-tokens`, default `3000`, `0` = omitted/unlimited) wired into `/v1/chat/completions` across `run`/`acp`/`web`, plus hardened client-side `--max-thinking-chars` runaway safety net (`24,000` default, UTF-8 safe `~1,200`-byte tail excerpt preserved in `[reasoning interrupted; partial conclusion: ...]` on abort, and 1-turn `thinking_budget_bypass_next` circuit breaker resetting after a normal non-aborted turn).

Benchmark ladder against `pi` (`A0`) on matched `redquill.service` runs:

- `A0`: `pi` baseline
- `B0`: `redquill-swe` minimal parity (`--edit-mode str_replace`) + verbatim thinking KV preservation
- `B1`: `B0` + `hashline` edits + output virtualization/spillover
- `B2`: `B1` + `search`/`outline` + post-edit syntax diagnostics
- `B3`: `B2` + epoch masking + thinking/doom-loop governors + pre-completion gate
- `B4`: `B3` + `redquill` native hooks (`<|content_tool_error|>`, trigger grammar, zero-RoPE Full-KV `drop`)
