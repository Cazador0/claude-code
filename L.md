# L.md — Local Harness Project Ledger

> Author: Anthropic Principal Engineer (Claude Code) persona
> Branch: `claude/analyze-project-architecture-sH8oI`
> Date: 2026-05-01
> Scope: end-to-end study of the Claude Code harness in this repo + plan for a local MLX-backed equivalent.

---

## 0. What this repo actually contains (and what it does not)

The repository at `anthropics/claude-code` is the **public distribution + GitHub integration surface**, not the harness source. The agent runtime ships as a minified bundle in the npm package `@anthropic-ai/claude-code`.

Repo inventory (100% enumerated):

| Path | Purpose |
|---|---|
| `README.md` | Install + usage overview |
| `CHANGELOG.md` | Versioned feature log (1.0.8 → 1.0.22 visible) |
| `LICENSE.md` | Anthropic commercial terms reference |
| `SECURITY.md` | HackerOne disclosure pointer |
| `.devcontainer/Dockerfile` | Node 20 sandbox image, installs `@anthropic-ai/claude-code` globally, sets up `node` user |
| `.devcontainer/devcontainer.json` | Mounts `~/.claude` config volume, sets `CLAUDE_CONFIG_DIR`, `NODE_OPTIONS=--max-old-space-size=4096`, runs firewall on create |
| `.devcontainer/init-firewall.sh` | iptables/ipset whitelist: `api.anthropic.com`, `registry.npmjs.org`, `sentry.io`, `statsig.*`, GitHub meta ranges |
| `.github/workflows/claude.yml` | `@claude` mention trigger → `anthropics/claude-code-action@beta` |
| `.github/workflows/claude-issue-triage.yml` | Auto-label new issues |
| `.github/actions/claude-code-action/action.yml` | Composite action: `npm i -g`, optional GitHub MCP via `claude mcp add-json`, runs `claude -p --verbose --output-format stream-json … --allowedTools …` |
| `.github/actions/claude-issue-triage-action/action.yml` | Triage prompt, restricts allowedTools to `Bash(gh label list)` + `mcp__github__*` |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Bug template (platform: API / Bedrock / Vertex) |
| `.vscode/extensions.json` | Recommends ESLint, Prettier, GitLens |
| `demo.gif` | Marketing asset |

> **Honest disclosure for Task #1:** "Understand 100% of the harness code" cannot be satisfied from this repo because the harness JS/TS source is closed-source and minified. The architecture below is reconstructed from (a) the runtime contract this session exposes (system prompt, tool list, deferred-tool catalog, skills, hooks model, environment block), (b) the CLI surface revealed by `action.yml` flags, (c) the changelog, and (d) the devcontainer/firewall topology. Anything not directly observable is labelled **[inferred]**.

---

## 1. Claude Code Harness — Architectural Report

### 1.1 Process topology

```
┌──────────────────────────────────────────────────────┐
│  claude (Node CLI, single long-lived process)        │
│  ──────────────────────────────────────────────────  │
│  • TUI / Ink-based renderer  [inferred]              │
│  • Conversation state machine                        │
│  • Tool dispatcher + permission gate                 │
│  • Hook executor (shell)                             │
│  • MCP client pool (stdio + SSE)                     │
│  • Statsig flag client, Sentry, OTel exporter        │
│         │                                            │
│         ├── HTTPS → api.anthropic.com (Messages API) │
│         ├── stdio  → MCP servers (e.g. github)       │
│         └── exec   → user shell tools (Bash/Edit/…)  │
└──────────────────────────────────────────────────────┘
```

Outbound network is **strictly allow-listed** by `init-firewall.sh`: only `api.anthropic.com`, `registry.npmjs.org`, `sentry.io`, `statsig.{anthropic.com,com}`, and GitHub IP ranges. Everything else is dropped at the iptables policy level. This is the security envelope: the harness itself can call any tool the user permits, but the network can only reach those domains.

### 1.2 Conversation loop (the core "agent")

The loop, as evidenced by the `--output-format stream-json` flag and the live tool-result protocol, is a classic ReAct/tool-use loop on top of Anthropic's Messages API:

1. **Compose request** — system prompt + persisted message history + last user/tool-result message, plus a **tool catalog** (JSON Schema list).
2. **Stream completion** — assistant emits text deltas and `tool_use` content blocks.
3. **Gate** — for each `tool_use`, run permission check (mode + per-tool allow-list + hook prompts).
4. **Dispatch** — invoke built-in tool, MCP tool, or shell.
5. **Append `tool_result`** — text/image/structured content, with `tool_use_id` correlation.
6. **Repeat** until the assistant emits no more `tool_use` (turn ends) or a stop condition fires (token budget, hook, user interrupt).

A separate **compaction** path (mentioned in CHANGELOG 1.0.11 "todo list handling during compaction" and the system reminder "system will automatically compress prior messages") summarizes earlier turns when the context window is near full. **[inferred]** This is implemented as an out-of-band call to a smaller model with an instruction to preserve tool-use ↔ tool-result pairings.

### 1.3 Tool model

Tools come in three tiers, all surfaced to the model as JSON-Schema function declarations:

1. **Built-in (always loaded)** — exposed in this session: `Agent`, `Bash`, `Edit`, `Read`, `Skill`, `ToolSearch`, `Write`. Each has a strict input schema and rich tool-use guidance baked into the description (e.g. `Bash` blocks `cat/sed/awk/echo` in favour of `Read/Edit/Write`).
2. **Deferred (lazy-loaded)** — `AskUserQuestion`, `ExitPlanMode`, `Monitor`, `NotebookEdit`, `PushNotification`, `TodoWrite`, `WebFetch`, `WebSearch`, plus all `mcp__github__*`. They appear by name only; the model must call `ToolSearch` with `select:<name>` to materialize the schema before use. This is a **context-window optimization**: only ~7 tool schemas are billed to every turn; the rest are paged in on demand.
3. **MCP tools** — discovered at startup from configured MCP servers (`claude mcp add-json …`). Namespaced as `mcp__<server>__<tool>`. The composite action wires the GitHub MCP via Docker `ghcr.io/github/github-mcp-server`.

### 1.4 Sub-agents

The `Agent` tool spawns a **child conversation** with a different system prompt and a restricted toolset. Visible subagent types in this session: `claude-code-guide`, `Explore` (read-only search), `general-purpose`, `Plan`, `statusline-setup`. Key contract:

- Parent passes a self-contained prompt; the child has **no access to parent context**.
- Parent receives one final message; tool calls inside the child are not surfaced.
- Optional `isolation: "worktree"` creates a temp git worktree → safe parallel edits.
- Optional `run_in_background: true` returns control immediately and notifies on completion.
- Optional `model` override (`opus` / `sonnet` / `haiku`) — cost/latency knob.

This is the **scaling primitive**: research, parallel exploration, and code review are pushed into bounded, throwaway contexts so the parent's window stays clean.

### 1.5 Skills

Skills are **user-invocable named playbooks** (e.g. `/init`, `/review`, `/security-review`, `/simplify`, `/loop`, `claude-api`). They are listed in a `system-reminder` block and invoked via the `Skill` tool. Conceptually they are a manifest + body of instructions that gets injected when triggered. The `update-config` skill reveals that automated behaviours ("from now on when X") **must** be installed as hooks in `settings.json` because the harness — not Claude — is the deterministic executor.

### 1.6 Hooks

User-defined shell commands keyed to lifecycle events (e.g. `user-prompt-submit`, post-tool-call, session-stop). Their stdout/stderr is fed back to the model as if from the user. Hooks are configured in `~/.claude/settings.json` and `<project>/.claude/settings.json`. They are the only path for **deterministic, harness-enforced** behaviours.

### 1.7 Permissions

Three-axis gate, evaluated on every `tool_use`:
1. **Permission mode** — `default`, `acceptEdits`, `plan`, `bypassPermissions` **[inferred from public docs]**.
2. **Settings allow/deny lists** — e.g. `Bash(gh label list)` matches a regex on the rendered command.
3. **Per-call user prompt** — if neither granted nor denied, the TUI asks. The `--allowedTools` CLI flag pre-grants for non-interactive runs.

### 1.8 Session/state persistence

`CLAUDE_CONFIG_DIR=/home/node/.claude` (volume-mounted in the devcontainer). Stored: settings, MCP server list, session transcripts, persisted history, OAuth tokens. CHANGELOG 1.0.18 mentions "session storage performance" — implying SQLite or per-session JSONL **[inferred]**.

### 1.9 Authentication & model routing

Three providers (per bug-report template): Anthropic API, AWS Bedrock, Google Vertex AI. CHANGELOG 1.0.11 adds Pro/Max subscriptions via OAuth; `/upgrade` for plan switching. Region fallback for Vertex via `CLOUD_ML_REGION`.

### 1.10 Telemetry

OTel exporter (CHANGELOG 1.0.8: default interval 1s → 5s), Sentry for crashes, Statsig for feature flags. All traffic confined to the firewall whitelist.

### 1.11 IDE / editor surfaces

CLI, macOS/Windows desktop, VS Code & JetBrains extensions, web (`claude.ai/code`). The VS Code diff tool is invoked by the `Edit` flow (CHANGELOG 1.0.17: crash fixes when invoked rapidly) — so editing flows through the IDE plugin when present, rather than writing files blindly.

### 1.12 Streaming I/O contract (`stream-json`)

From `claude-code-action`:
```
claude -p --verbose --output-format stream-json "$(cat prompt.txt)" --allowedTools "…"
```
Output is a **NDJSON stream of message events** ending in a `system` summary message whose `result` field is the final assistant text. `parent_tool_use_id` (CHANGELOG 1.0.17) propagates from sub-tasks so consumers can reconstruct the call tree. Final-cost field renamed to `total_cost_usd` in 1.0.22 (SDK breaking change).

### 1.13 Environment-context injection

Each turn carries a system block listing: working dir, git status, platform/OS, shell, model id + family, knowledge cutoff, IDE surfaces. It is regenerated server-side on the harness side and **shipped on every request** to keep the model's situational awareness fresh. Ephemeral session context (date, currentDate, available skills, deferred-tool list) is delivered via `<system-reminder>` injections.

### 1.14 Safety posture (observed in this very prompt)

- Refuse destructive/offensive security work; permit defensive + CTF.
- Never fabricate URLs.
- Never `--no-verify` / `--no-gpg-sign` unless asked.
- Confirm before destructive git, force-push, dependency downgrades, public messaging.
- Heredoc commit messages with the session URL footer.
- Never amend after a hook failure.

---

## 2. Building a Simplified, Scalable, Local Harness with MLX

Goal: a single-binary local agent that mirrors the loop, sub-agent, tool, hook, and MCP semantics above, but runs **entirely on-device** with an MLX-served LLM.

### 2.1 Stack choice

| Layer | Choice | Rationale |
|---|---|---|
| Runtime | **Python 3.12** | MLX is first-class Python; rich tooling; quick iteration |
| Inference | **`mlx-lm`** serving e.g. `mlx-community/Qwen2.5-Coder-32B-Instruct-4bit` or `Llama-3.3-70B-Instruct-4bit` | Apple-silicon native, unified memory, fast prompt eval |
| API shape | **OpenAI-compatible** `/v1/chat/completions` via `mlx-lm.server` | Lets us reuse a stable tool-call schema |
| Orchestrator | Custom async Python (`asyncio` + `httpx`) | Matches MCP stdio semantics |
| MCP | **Official `mcp` Python SDK** | Drop-in compatibility with existing servers |
| TUI | **Textual** (Rich-based) | Mature, async-native |
| State | **SQLite** + per-session JSONL transcript | Mirrors what Claude Code [inferred] does |
| Permissions | YAML allow/deny + interactive prompt | Same 3-axis model |
| Sandbox | macOS `sandbox-exec` profile + per-cwd worktree | Local equivalent of the iptables firewall |

### 2.2 Component design

```
local-agent/
├── pyproject.toml
├── localagent/
│   ├── __main__.py            # CLI entry: `localagent`, `localagent -p`, --output-format
│   ├── llm/
│   │   ├── mlx_client.py      # async client to mlx-lm.server
│   │   └── tool_translator.py # convert built-in tool schemas ↔ OpenAI function-call format
│   ├── loop.py                # the ReAct/tool-use loop
│   ├── compaction.py          # window-pressure summarizer (uses smaller MLX model)
│   ├── tools/
│   │   ├── base.py            # Tool ABC: name, schema, run(args, ctx)
│   │   ├── bash.py            # subprocess.run with timeout + sandbox
│   │   ├── read.py write.py edit.py
│   │   ├── grep.py glob.py
│   │   ├── todo.py            # in-memory + persisted todo list
│   │   └── agent.py           # spawns sub-loop with restricted toolset
│   ├── deferred.py            # lazy schema registry + `tool_search` tool
│   ├── mcp/
│   │   ├── client.py          # stdio+SSE clients
│   │   └── registry.py        # per-session attached servers
│   ├── skills/
│   │   ├── loader.py          # parses ~/.localagent/skills/<name>/SKILL.md
│   │   └── runner.py
│   ├── hooks/
│   │   └── runner.py          # exec shell, surface stdout to next turn
│   ├── permissions.py         # mode + allow/deny + interactive
│   ├── state/
│   │   ├── session.py         # SQLite-backed
│   │   └── transcript.py      # JSONL append-only
│   ├── tui/
│   │   └── app.py             # Textual UI; matches input/output contract
│   └── server.py              # optional HTTP for IDE plugin parity
└── tests/                     # pytest, golden-file loop tests
```

### 2.3 Loop pseudocode

```python
async def run(session, user_msg):
    session.append("user", user_msg)
    while True:
        req = build_request(session, tools=registry.visible(session))
        async for event in mlx.stream(req):
            session.record(event)
            yield event
        if not session.last.has_tool_use:
            return
        for call in session.last.tool_uses:
            if not permissions.allow(call, session): 
                result = await prompt_user(call)
            else:
                result = await dispatch(call, ctx=session.ctx)
            session.append_tool_result(call.id, result)
            await hooks.fire("post_tool_call", call, result)
        if session.tokens_used > THRESHOLD:
            await compact(session)
```

### 2.4 Sub-agent primitive

Same `Agent` tool surface. Implementation: spawn a fresh `Session` with (a) different system prompt, (b) tool whitelist, (c) optional `worktree` that runs `git worktree add`, (d) optional `background=True` returning a future to the parent's UI. This matches the parent contract one-to-one — no model-side learning curve.

### 2.5 Deferred-tool optimization

Keep ~7 default tools loaded; everything else (notebook tools, MCP toolsets, web search, push notifications) is **declared by name only** in a `<system-reminder>`-style preamble. The model must call `tool_search` with `select:<name>[,<name>]` to materialize schemas. Saves ~30–60% of the per-turn input-token bill on long conversations.

### 2.6 Compaction

Threshold: 70% of model context. Take messages older than the most recent N tool-use/tool-result pairs, summarize via a smaller MLX model (e.g. `Qwen2.5-3B-Instruct-4bit`), preserve unmatched tool-use IDs by keeping their full pair. Replace the prefix with the summary block.

### 2.7 Permissions & sandbox

- `~/.localagent/settings.json` — global allow/deny.
- `<repo>/.localagent/settings.json` — project overrides.
- For Bash: render the full command, match against regex allow-list (`Bash(gh label list)`-style), then run inside a `sandbox-exec` profile that blocks network by default and limits writes to the project root. Network-allowed tools (`web_fetch`) bypass the network deny via a profile of their own.

### 2.8 MCP parity

Use the official `mcp` Python SDK. `localagent mcp add-json <name> <json>` mirrors the `claude mcp add-json` CLI verb. Auto-reconnect SSE servers (CHANGELOG 1.0.18 lesson). Respect `MCP_TIMEOUT` / `MCP_TOOL_TIMEOUT`.

### 2.9 Streaming output contract

Implement `--output-format stream-json` byte-for-byte compatible with Claude Code's NDJSON message stream so existing GitHub Actions / scripts can target either backend. Final summary message includes `total_cost_usd: 0.0` for the local case (or compute electricity proxy).

### 2.10 Scalability vectors

- **Sub-agent fan-out** is parallelism: an `M3 Max 128GB` can run a 32B-coder for the parent and a 7B-instruct for a fleet of cheap explorers concurrently — route by task class via `model` override.
- **Worktree isolation** lets background sub-agents do destructive edits in sibling working trees without blocking the user.
- **Cache**: KV-cache reuse across turns (mlx-lm `prompt_cache`) for the static system+tool-catalog prefix → 5–10× speedup on long sessions.
- **Tool batching**: the loop already invokes independent `tool_use`s in order; an extension can run them concurrently when the model emits multiple in one turn.

### 2.11 What is intentionally cut for v1

- No telemetry / Sentry / Statsig.
- No OAuth / cloud auth — it's local.
- No IDE plugins — start with TUI; add a thin VS Code wrapper later.
- No multi-cloud routing — single MLX backend.
- No `/upgrade`, `/cost`, marketing flows.

---

## 3. Memory-Retention Prompts (the original Task #3 deliverable)

These are designed as **system-prompt fragments** to be persisted in `~/.localagent/CLAUDE.md` (or the equivalent for any harness) so the agent re-reads them on every session start. Use exactly as written.

### 3.1 Coding best practices — retention prompt

```
You are a senior engineer. Carry these rules forward in every coding turn:

1. Read before writing. Prefer Edit over Write; only Write to create new files.
2. Make the smallest change that solves the stated problem. No drive-by refactors,
   no speculative abstractions, no comments explaining what well-named code already says.
3. No backwards-compat shims, dead-code re-exports, or "_legacy" renames unless the user
   explicitly asks for them. Delete unused code outright.
4. Validate at boundaries (user input, network, FS), trust internal callers. Do not add
   defensive try/except around code paths that cannot fail.
5. Three similar lines beats a premature abstraction. Wait for the third repetition
   before extracting.
6. Never bypass safety: no --no-verify, --force, --no-gpg-sign, rm -rf, or destructive
   git ops without explicit user confirmation in the same turn.
7. Test what you change. For UI: actually load the page. For logic: run the test file.
   If you can't verify, say so explicitly — do not claim "done" on faith.
8. Concurrency rule: if N tool calls have no data dependency, issue them in parallel.
9. Commit only when asked. Use HEREDOC commit messages, never amend after a hook fail.
10. End each turn with a one-sentence summary: what changed and what's next.
```

### 3.2 Continuous-session loop — retention prompt

```
You operate inside a long-running session. To deliver end-to-end:

1. On task receipt, restate the goal in one sentence and the acceptance criteria
   in three bullets. Do not start work until both are written down (TodoWrite).
2. Decompose into ≤5 tasks. Each task names: (a) the file(s) to touch, (b) the
   verification step, (c) the rollback if it fails.
3. Mark exactly one task in_progress at a time. Mark complete the instant the
   verification step passes — never batch.
4. After each completed task, ask: "is the user-visible goal closer?" If no,
   stop and re-plan. Do not chase yak-shaves.
5. Blockers: when stuck for >2 tool calls on the same error, change strategy —
   read a different file, ask the user, or spawn an Explore sub-agent. Never
   loop on the same fix.
6. Context discipline: if a tool returned data you'll need 3+ turns from now,
   write it into the response so it survives compaction.
7. Sub-agents: delegate broad search, independent reviews, and parallel edits
   (worktree). Pass them self-contained prompts — they cannot see your context.
8. Definition of done: code merged-or-stageable, tests green, user told what
   changed and what's left. No "I think this works."
9. If the session is interrupted, the next turn must begin by reading the
   persisted todo list and resuming the in_progress task verbatim.
```

### 3.3 Claude Code harness — retention prompt

```
Internalize the harness model so you exploit it correctly:

1. You run inside a ReAct loop on the Anthropic Messages API. Each turn:
   system + history + tool catalog → assistant text + tool_use blocks → harness
   gates each tool_use → tool_result → repeat until no tool_use.
2. The harness — not you — enforces permissions, hooks, compaction, and timeouts.
   Automated/recurring behaviours must be installed via settings.json hooks; you
   cannot promise "from now on I will…" without writing the hook.
3. Tool tiers: built-in (always loaded), deferred (load via ToolSearch
   select:<name>), MCP (mcp__server__tool, configured at startup). Prefer
   dedicated tools to Bash; never cat/sed/awk when Read/Edit suffices.
4. Sub-agents have ZERO context from your conversation. Brief them as if they
   walked in cold: goal, prior findings, exact file paths, expected output
   length. Never write "based on my findings, fix it" — that pushes synthesis
   onto an agent that cannot synthesize.
5. Network is firewall-restricted to api.anthropic.com, registry.npmjs.org,
   sentry.io, statsig.*, and GitHub IP ranges. Do not propose tools that need
   other domains without warning the user.
6. Streaming output uses --output-format stream-json (NDJSON). The final
   `system` message carries `result` and `total_cost_usd`. Downstream scripts
   parse the last array element.
7. Sessions persist under $CLAUDE_CONFIG_DIR (default ~/.claude). Settings,
   MCP servers, transcripts, and skills live there. Project-local overrides
   live in <repo>/.claude/.
8. Skills are user-invocable playbooks. When the user types /<name> or you see
   it in available-skills, invoke via the Skill tool — do not paraphrase.
9. The environment block (cwd, git, platform, model id) is reshipped each
   request. Do not cache it; re-read it.
10. Honest about limits: the harness source is closed; you reason from the
    runtime contract, not from internal source. Say so when asked.
```

---

## 4. Project Tasks (Task #4 deliverable)

Numbering: `T-<n>`. Status defaults to `todo`. Effort in T-shirt sizes.

| ID | Task | Depends on | Size |
|---|---|---|---|
| T-01 | Repository scaffold (`pyproject.toml`, layout, CI) | — | S |
| T-02 | MLX server bootstrap (`mlx-lm.server`, model config, healthcheck) | T-01 | S |
| T-03 | Async LLM client + OpenAI-compatible request builder | T-02 | M |
| T-04 | Tool ABC + JSON-Schema generation from Pydantic | T-01 | S |
| T-05 | Built-in tools: `Read`, `Write`, `Edit` | T-04 | M |
| T-06 | Built-in tool: `Bash` with timeout + sandbox-exec profile | T-04 | M |
| T-07 | Built-in tools: `Grep`, `Glob` | T-04 | S |
| T-08 | Built-in tool: `TodoWrite` (persisted) | T-04, T-15 | S |
| T-09 | ReAct loop (`loop.py`) with stream parsing | T-03, T-04 | L |
| T-10 | Permissions module: 3-axis gate (mode, allow/deny, interactive) | T-09 | M |
| T-11 | Hook runner (settings.json schema, pre/post events) | T-09 | M |
| T-12 | Compaction service (small-model summarizer, pair-preserving) | T-09 | M |
| T-13 | Deferred-tool registry + `ToolSearch` tool | T-04, T-09 | M |
| T-14 | `Agent` tool: sub-session, restricted tools, worktree, background mode | T-09 | L |
| T-15 | SQLite + JSONL state layer (sessions, transcripts, todos) | T-01 | M |
| T-16 | MCP client (stdio + SSE), `localagent mcp add-json` CLI verb | T-09 | L |
| T-17 | Skills loader: `~/.localagent/skills/<name>/SKILL.md` parser + injector | T-09 | M |
| T-18 | Built-in tool: `WebFetch` (deferred), `WebSearch` (deferred) | T-13 | M |
| T-19 | Textual TUI (REPL, slash-commands, permission prompts) | T-09, T-10 | L |
| T-20 | CLI flags: `-p`, `--verbose`, `--output-format stream-json`, `--allowedTools` | T-09 | S |
| T-21 | NDJSON streaming output bytes-for-bytes parity with Claude Code | T-20 | M |
| T-22 | Settings cascade: user → project → CLI flags | T-10 | S |
| T-23 | Memory-retention bootstrap: load `CLAUDE.md` / `L.md` into system | T-09 | S |
| T-24 | Sandbox profile (macOS `sandbox-exec`) + Linux `bwrap` fallback | T-06 | M |
| T-25 | KV-cache reuse for static prefix (mlx-lm prompt_cache) | T-03 | M |
| T-26 | Concurrent tool dispatch when calls are independent | T-09 | S |
| T-27 | Test harness: golden-file loop tests, tool unit tests, MCP mock | T-04..T-09 | L |
| T-28 | Documentation: quickstart, settings reference, hook recipes, skill authoring | most | M |
| T-29 | Packaging: PyPI + Homebrew formula | T-28 | S |
| T-30 | Telemetry-free crash log (local file only, opt-in) | T-09 | S |

---

## 5. User Stories (Task #5 deliverable)

Story format: **As a `<role>`, I want `<capability>`, so that `<value>`.**
Acceptance criteria use Given/When/Then.

---

### US-01 — Local single-binary install (T-01, T-29)
**As a** macOS developer with no cloud account,
**I want** to install `localagent` via Homebrew,
**so that** I can run an agentic CLI without sending code off-device.

**Acceptance**
- Given a fresh M-series Mac, when I run `brew install localagent && localagent --version`, then a version string prints in <2s.
- Given no network, when I launch `localagent`, then startup succeeds.

---

### US-02 — Local LLM inference (T-02, T-03)
**As a** developer,
**I want** the agent to use a locally served MLX model,
**so that** my source code never leaves the laptop.

**Acceptance**
- Given `localagent serve --model qwen2.5-coder-32b-4bit`, when the server is up, then `localagent "say hi"` prints a response and `lsof` shows no outbound TCP except localhost.

---

### US-03 — Read/Write/Edit files (T-05)
**As a** user pairing on code,
**I want** the agent to read, write, and surgically edit files,
**so that** it can complete coding tasks.

**Acceptance**
- Given a file `foo.py`, when the agent calls `Edit` with old/new strings, then only the matched bytes change and a unified diff is shown.
- Given the agent has not Read a file, when it tries to Edit it, then Edit returns an error (mirrors Claude Code's contract).

---

### US-04 — Sandboxed Bash (T-06, T-24)
**As a** security-conscious user,
**I want** Bash commands to run in a sandbox profile,
**so that** an LLM error cannot exfiltrate or destroy data.

**Acceptance**
- Given default profile, when the agent runs `curl https://example.com`, then the call fails with a sandbox-violation log.
- Given `--unsandboxed` flag, when the same command runs, then it succeeds.
- Given a write outside the project root, then it is denied.

---

### US-05 — Permission gate (T-10, T-22)
**As a** user,
**I want** to allow/deny tools per-project and per-tool,
**so that** I never get an unexpected destructive call.

**Acceptance**
- Given `.localagent/settings.json` with `"deny": ["Bash(rm *)"]`, when the agent emits `rm foo`, then it is blocked without prompting.
- Given `--allowedTools "Bash(npm test)"`, when running `-p`, then `npm test` runs without prompts and any other Bash call is denied.

---

### US-06 — Hooks (T-11)
**As a** team lead,
**I want** to register a `post_tool_call` hook that runs `prettier --write`,
**so that** every Edit auto-formats.

**Acceptance**
- Given a hook in `settings.json`, when an Edit completes, then the configured command runs and its stdout is fed to the next assistant turn.
- Given the hook exits non-zero, then the harness surfaces the error to the model.

---

### US-07 — TodoWrite-driven session loop (T-08, T-23)
**As a** user delegating a multi-step deliverable,
**I want** the agent to maintain a persistent todo list,
**so that** I can interrupt and resume.

**Acceptance**
- Given an interrupted session, when I run `localagent resume`, then the prior in-progress todo is read aloud and work continues.
- Given exactly one task, when set in_progress, then no other task is in_progress at the same time.

---

### US-08 — Sub-agents (T-14)
**As a** user with a large codebase,
**I want** to spawn an Explore sub-agent,
**so that** broad searches don't pollute my main context.

**Acceptance**
- Given an Agent call with `subagent_type=explore`, when it completes, then only its final summary is appended to the parent session.
- Given `isolation=worktree`, when the sub-agent edits files, then the changes appear in `<repo>/.worktrees/<id>/` and are reported back, not merged automatically.
- Given `run_in_background=true`, then the parent receives a future and a notification on completion.

---

### US-09 — Deferred-tool loading (T-13)
**As a** cost-aware user,
**I want** rarely-used tool schemas to load on demand,
**so that** my per-turn token bill stays small.

**Acceptance**
- Given a fresh session, when I inspect the request, then ≤7 tool schemas are sent.
- Given the model calls `ToolSearch select:NotebookEdit`, when the next turn fires, then NotebookEdit's schema is included.

---

### US-10 — MCP integration (T-16)
**As a** user,
**I want** to add MCP servers (e.g. GitHub),
**so that** I can use the same MCP ecosystem as Claude Code.

**Acceptance**
- Given `localagent mcp add-json github '{"command":"docker","args":[…]}'`, when I start a session, then `mcp__github__*` tools are discoverable.
- Given an SSE MCP server drops, when reconnect succeeds, then sessions continue without restart.

---

### US-11 — Skills (T-17)
**As a** team,
**I want** shared skills (`/review`, `/security-review`),
**so that** every dev triggers the same playbook.

**Acceptance**
- Given a skill at `~/.localagent/skills/review/SKILL.md`, when I type `/review`, then the body is injected as a system reminder.
- Given two skills with the same name (user vs project), then the project version wins.

---

### US-12 — Streaming output parity (T-20, T-21)
**As a** CI author,
**I want** `localagent -p --output-format stream-json` to produce the same NDJSON shape as `claude -p`,
**so that** existing GitHub Actions can swap backends.

**Acceptance**
- Given the same prompt, when both CLIs run, then their last NDJSON message has the same key set (`type`, `subtype`, `result`, `total_cost_usd`, `parent_tool_use_id` propagation).

---

### US-13 — Compaction (T-12)
**As a** user in a long session,
**I want** older turns auto-summarized,
**so that** the session never crashes from context overflow.

**Acceptance**
- Given context usage >70%, when the next turn starts, then a compaction pass runs first and tool_use/tool_result IDs remain paired.
- Given an unmatched tool_use exists in the prefix, then it is preserved verbatim.

---

### US-14 — KV-cache reuse (T-25)
**As a** user,
**I want** the static system+tool prefix cached across turns,
**so that** prompt-eval latency stays low.

**Acceptance**
- Given turn 2+, when the request fires, then mlx-lm prompt_cache hit is logged and time-to-first-token drops ≥5× vs turn 1.

---

### US-15 — Memory-retention bootstrap (T-23)
**As a** user,
**I want** `L.md`/`CLAUDE.md` injected into the system prompt,
**so that** my coding standards and harness understanding persist across sessions.

**Acceptance**
- Given an `L.md` in the project root, when a session starts, then sections 3.1–3.3 are appended to the system prompt and visible in `--verbose` output.

---

### US-16 — Tests & golden files (T-27)
**As a** maintainer,
**I want** golden-file tests for the loop and each built-in tool,
**so that** regressions in tool semantics are caught in CI.

**Acceptance**
- Given a recorded session fixture, when `pytest` runs, then the loop reproduces the same tool-use sequence byte-for-byte (modulo timestamps).

---

### US-17 — Documentation (T-28)
**As a** new user,
**I want** a quickstart, settings reference, hook recipes, and skill-authoring guide,
**so that** I am productive in <30 minutes.

**Acceptance**
- Given the docs site, when I follow Quickstart, then I run my first agent turn before reaching the third heading.

---

## 6. Open questions / risks

1. **Model quality gap.** A 4-bit 32B local model will trail Claude Opus on tool-use reliability — particularly on long sub-agent prompts. Mitigate with stricter JSON-Schema validation + retry-on-malformed-tool-call.
2. **Sandbox parity on Linux.** `sandbox-exec` is macOS-only; bubblewrap (`bwrap`) is the closest equivalent and behaves differently. T-24 must keep both profiles in sync.
3. **MCP timeouts.** The official Python SDK's stdio reconnect is less battle-tested than Claude Code's. Plan to fork & harden.
4. **License of MLX models.** Several Llama-derived weights forbid commercial redistribution; `localagent` should ship without weights and pull on first run.
5. **Source-of-truth limitation.** Section 1 is reconstructed from runtime behaviour, not from the harness source. Anything labelled **[inferred]** should be revisited if/when official docs clarify.

---

*End of L.md.*
