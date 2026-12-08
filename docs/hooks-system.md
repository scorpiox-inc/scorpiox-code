# Event Hooks in SCORPIOX CODE: Folder-Based Automation Architecture

Every agent harness lets you react to what the agent is doing. Most of them bolt it on the hard way: a JSON config file you hand-edit, a plugin runtime you must compile, a YAML manifest you have to understand. SCORPIOX CODE takes the opposite route — **the hook system is just a folder**. You drop a script into the folder named after the event, and that is the whole setup. No manifest, no schema, no build step, no trust-review ceremony.

This page explains how the folder-based hook system works in practice: the events, the arguments your scripts receive, the difference between synchronous and asynchronous hooks, and how SCORPIOX CODE's "zero-config" approach compares to Pi, Hermes, Codex, and Claude Code.

Docs for SCORPIOX CODE @ `b978da9`.

---

## The mental model: one folder per event

Everything lives under `.scorpiox/hooks/` in the working directory. Each lifecycle event gets its own subfolder. When SCORPIOX CODE fires that event, it runs every script it finds inside the matching folder — nothing else.

```
.scorpiox/
  hooks/
    session_start/
      01-greet.sh
      sync-00-protect.sh
    user_message/
      01-log.sh
    api_error/
      01-notify.sh
    tool_use/
      sync-00-audit.sh
    ...
  sessions/
    2026_02_10_cool_newton/
      hooks.log
```

If the event folder does not exist, SCORPIOX CODE does nothing — it is not an error. If it exists but is empty, SCORPIOX CODE also does nothing. There is no registry to keep in sync and no "hook not found" failure mode. **The filesystem is the configuration.**

---

## The events

SCORPIOX CODE ships with a fixed set of lifecycle events. The complete list is always available at runtime:

```
$ scorpiox-hook events
```

| Event | When it fires | Sample JSON in `$4` |
|-------|---------------|---------------------|
| `session_start` | A new session begins | `{"model":"opus","provider":"claude_code"}` |
| `session_end` | The session ends cleanly | `{}` |
| `session_clear` | The user runs `/clear` | `{}` |
| `user_message` | The user submits a message | `{"len":42}` |
| `agent_run_start` | The agent begins processing a turn | `{"msg_len":42}` |
| `agent_complete` | The agent finishes a run | `{"turns":3,"history":8}` |
| `agent_idle` | The agent is fully stopped, waiting at the prompt | `{}` |
| `subagent_complete` | A sub-agent finishes a run | `{"turns":3,"history":8}` |
| `agent_cancelled` | The user cancels the agent | `{"reason":"user","turns":2}` |
| `tool_use` | A tool is invoked | `{"tool":"Bash","id":"toolu_01abc"}` |
| `mcp_call` | An MCP server tool is called | `{"server":"filesystem","tool":"read_file"}` |
| `api_response` | A model API response is received | `{"turn":1,"in_tokens":3721,"out_tokens":331}` |
| `api_error` | A model API error occurs | `{"error":"rate_limited","status":429}` |
| `api_retry_wait` | A transient API error, agent waiting to resend | `{"http_code":429,"attempt":1,"delay_ms":30000}` |
| `api_retry_resume` | The agent resumes after the retry wait | `{"attempt":1,"turn":36}` |
| `api_retry_exhausted` | All retries are spent, the loop stops | `{"http_code":429,"attempts":10}` |
| `compact` | The conversation has been compacted | `{"from":50,"to":12}` |
| `hook_failed` | An agentless hook exited non-zero | `{"exit_code":1,"hook":"session_start"}` |

A few design notes:

- **Unknown events are accepted.** If you or a custom integration fires an event name that is not in the table above, SCORPIOX CODE silently no-ops if the folder does not exist, and runs the folder if it does. You are free to extend the system with your own event names without touching any built-in code.
- **The retry events are first-class.** Rate limits, throttling, and exponential backoff are part of normal operation, not edge cases. If your automation depends on knowing *why* a turn is slow, the `api_retry_wait` / `api_retry_resume` / `api_retry_exhausted` trio tells you exactly what is happening, with the attempt count, the HTTP status, and the delay in milliseconds.
- **`compact` is a distinct event.** Compaction is not a background detail — it is something you can log, audit, or trigger an alert on the moment it happens, with the before/after turn counts in the payload.

---

## Naming your hook files

The filename is the entire configuration. There is no separate metadata file, no frontmatter, no `enabled: true` toggle.

| Filename pattern | Meaning |
|------------------|---------|
| `01-notify.sh` | **Async** (default). Fire-and-forget; runs in the background after the event. |
| `sync-01-validate.sh` | **Sync** (blocks). Runs before async hooks; its exit code is checked. |
| `_disabled.sh` | **Skipped.** Any leading underscore disables the hook without deleting it. |
| `.hidden.sh` | **Skipped.** Any leading dot also disables the hook. |

The numeric prefix controls **execution order** within each class. `00-`, `01-`, `02-`, etc. are run in sorted filename order, so you can compose a pipeline of small single-purpose scripts without them interfering with each other.

To temporarily disable a hook without deleting it, just rename it with a `_` or `.` prefix. To re-enable it, rename it back. There is no cache to clear.

### Supported script extensions

| Extension | How it is executed |
|-----------|--------------------|
| `.sh` | `/bin/sh <script> <args>` (CRLF line endings are auto-fixed on the fly) |
| `.ps1` | `pwsh -NoProfile -File <script> <args>` |
| `.py` | `python3 <script> <args>` |
| `.bat` / `.cmd` | `cmd.exe /c <script> <args>` (Windows only) |
| anything else | Direct execution — must have a shebang on Unix, or be a native executable |

Because the interpreter is chosen by extension, you do not need to set the executable bit on shell, PowerShell, or Python hooks. The hook runs the same way on every machine that has the matching interpreter installed.

---

## What your script receives

Every hook script gets **four positional arguments** in the same order, every time:

| Position | Value | Example |
|----------|-------|---------|
| `$1` | Event name | `session_start` |
| `$2` | Session ID (or the literal string `none`) | `2026_02_10_cool_newton` |
| `$3` | ISO timestamp | `2026-02-10T20:12:59Z` |
| `$4` | JSON payload, always valid JSON (empty object `{}` when there is nothing to send) | `{"model":"opus"}` |

In addition, four environment variables are set for convenience:

| Variable | Meaning |
|----------|---------|
| `SX_CWD` | Working directory at the time the hook ran |
| `SX_HOOKS_DIR` | The `.scorpiox/hooks` directory |
| `SX_EVENT` | Same as `$1` |
| `SX_SESSION_ID` | Same as `$2` |

### A real example

```sh
#!/bin/sh
# .scorpiox/hooks/api_error/01-notify.sh
# $1=event  $2=session  $3=timestamp  $4=json
case "$4" in
  *rate_limited*|*429*)
    notify-send "SCORPIOX CODE rate-limited" "session $2, $(date)"
    ;;
  *)
    logger "scorpiox: api error in session $2: $4"
    ;;
esac
```

```python
#!/usr/bin/env python3
# .scorpiox/hooks/tool_use/sync-00-audit.py
import json, sys, os
event, session, ts, payload = sys.argv[1], sys.argv[2], sys.argv[3], sys.argv[4]
data = json.loads(payload) if payload else {}
tool = data.get("tool")
if tool in ("Bash", "Edit"):
    with open(os.path.expanduser("~/.scorpiox/audit.log"), "a") as f:
        f.write(f"{ts} {session} {tool} {payload}\n")
```

Note that `sync-00-audit.py` is a **sync** hook — it runs before any async hooks in the same folder, and if it exits non-zero the async hooks for that event are skipped entirely. Use sync hooks as gates; use async hooks for everything else.

---

## Sync vs. async: what the difference actually does

This is the single most important design decision in the system, so it is worth being precise about.

### Sync hooks

- Run **first**, in sorted filename order, **sequentially**.
- **Block** the event pipeline until they finish.
- Their **exit code is checked**. If any sync hook exits non-zero, the pipeline **aborts** and the async hooks for that event are **not** run.
- Their stdout and stderr are captured into the log file.

Sync hooks are for things that must happen before anything else proceeds: validation, authorization, audit logging that you need to complete before the turn continues, rate-limit accounting.

### Async hooks

- Run **after** all sync hooks (only if no sync hook failed).
- Run **in parallel** — each one is forked as a detached background process.
- Their **exit code is logged but not enforced**. A failing async hook does not stop the agent.
- Their stdout and stderr are redirected to the log file, not the terminal.

Async hooks are for everything that is useful but not blocking: notifications, telemetry, file syncs, webhooks, metric pushes, anything where a crash in the hook should not crash the agent.

### Why this split matters

The common failure mode in other systems is a single hook that is both "do something important" and "do something that might fail." If the important part succeeds but the flaky part does not, the whole pipeline errors out. SCORPIOX CODE forces the decision at the filename: the hook you put in `sync-00-` is the one you trust to gate the pipeline, and the hooks you put in `01-`, `02-`, etc. are the ones you do not.

---

## Per-session logging

Every hook invocation is logged — start, captured output, exit code, and duration — to a log file resolved as follows:

| Condition | Log file |
|-----------|----------|
| A session is active and its session directory exists | `.scorpiox/sessions/<session_id>/hooks.log` |
| No session, or the session directory is missing | `.scorpiox/hooks/logs/hook.log` |

Each entry looks like this:

```
═══ [2026-02-10T20:12:59] api_error/01-notify.sh (async) ═══
<captured stdout/stderr>
── EXIT=0 (0.03s) ──
```

Because the log is **per-session**, you can open a specific session's hook log and see exactly which hooks ran, in what order, with what output, and how long each one took — without mixing it up with a different session's activity. This matters when you are debugging a production run: the hook log is a first-class artefact of the session, alongside the conversation transcript.

---

## The `scorpiox-hook` CLI

The `scorpiox-hook` binary is a standalone, zero-dependency helper for working with the hook system from the shell. It is the same code path the agent uses internally, so anything you can do with it, you can do from a script.

| Command | What it does |
|---------|--------------|
| `scorpiox-hook events` | Lists every known event with a one-line description. |
| `scorpiox-hook init` | Scaffolds all event folders under `.scorpiox/hooks/`. Idempotent — existing folders are left untouched. |
| `scorpiox-hook list [--event <name>]` | Lists installed hooks, their sync/async status, and the count of disabled hooks. |
| `scorpiox-hook test <event> [name] [--data '{json}']` | Runs a hook (or all hooks for an event) with the documented sample payload, or a `--data` override. Always runs synchronously so you see the output. |
| `scorpiox-hook install <event> <file> [--sync]` | Copies a script into the correct event folder. Pass `--sync` to prefix the destination filename with `sync-`. |
| `scorpiox-hook emit <event> [--data '{json}'] [--session <id>]` | Fires an event immediately. Useful for testing your own custom events, or for wiring hooks into external CI. |

### A typical setup flow

```
$ scorpiox-hook init
$ scorpiox-hook install api_error ./notify.sh
$ scorpiox-hook test api_error
$ scorpiox-hook list
```

That is the whole onboarding path. There is no config file to write, no restart required, and no "enable hooks" flag.

---

## How this compares to other agent harnesses

The hook problem is solved differently in every major agent harness. Here is how SCORPIOX CODE's folder-based approach sits next to the alternatives.

### Claude Code

Claude Code hooks are declared in `settings.json` (or `settings.local.json`), with each hook being a `command`, `http`, `mcp_tool`, or `prompt` entry keyed by event name and an optional `matcher` (a tool-name regex for `PreToolUse`/`PostToolUse`). Hooks are **always synchronous** with respect to the event that fires them — a `PreToolUse` hook that exits non-zero blocks the tool call. There is a newer async mode for notification-style hooks, but the core model is config-file-driven.

| Dimension | SCORPIOX CODE | Claude Code |
|-----------|---------------|-------------|
| Where hooks live | `.scorpiox/hooks/<event>/` folders | `settings.json` (user, project, or local) |
| What a hook is | A script file | A JSON entry with a `command` / `http` / `mcp_tool` / `prompt` |
| Sync/async | Explicit via filename prefix | Implicit per event type; opt-in `async` flag for notification hooks |
| Ordering | Sorted by filename within each class | Order of the `hooks` array in JSON |
| Disabling | Rename with `_` or `.` prefix | Remove or comment out the JSON entry |
| Script language | Any extension supported by the OS (`.sh`, `.ps1`, `.py`, `.bat`, native) | Shell commands (or HTTP / MCP / prompt handlers) |
| Per-session logging | Built-in, per-session log file | No built-in per-hook log; you redirect yourself |
| Custom events | Accepted silently if the folder exists | Not supported — the event set is fixed |

The fundamental difference: **Claude Code hooks are data; SCORPIOX CODE hooks are files.** A JSON entry is easier to generate programmatically, but it is also a schema you have to keep valid. A file is easier to inspect, harder to get wrong, and works with any tool that already understands the filesystem.

### Codex CLI

Codex hooks are declared in `hooks.json` or as inline `[hooks]` tables in `config.toml`, keyed by lifecycle event (`SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `UserPromptSubmit`, etc.). Each hook has a `matcher` (a tool-name pattern) and an array of handler objects with a `type` of `command` or `mcp_tool`. Codex has a **trust-review system**: non-managed hooks must be explicitly reviewed and trusted before they run, and the trust is tied to a content hash — edit the hook and it is marked for review again. There is also a `timeout` field per hook (default 600 s, 1–3 s for `SessionEnd`/`Interrupt`), an `async` flag, and a `statusMessage` that appears in the UI while the hook runs.

| Dimension | SCORPIOX CODE | Codex CLI |
|-----------|---------------|-----------|
| Where hooks live | `.scorpiox/hooks/<event>/` folders | `~/.codex/hooks.json`, `<repo>/.codex/hooks.json`, or `config.toml` |
| What a hook is | A script file | A JSON/TOML handler entry |
| Trust model | The filesystem is the trust boundary | Content-hash-based review and trust ceremony |
| Sync/async | Explicit via filename prefix | `async: true` flag per handler |
| Timeout | Fixed 30 s (internal constant) | Configurable per hook, default 600 s |
| Custom events | Accepted silently | Not supported — event set is fixed |
| Per-session logging | Built-in | No built-in per-hook log |

Codex's trust model is more rigorous in the sense that it forces an explicit decision per hook; SCORPIOX CODE's model is simpler in the sense that **placement is the decision**. You chose to write the file into the folder, so you are trusted. The trade-off is that there is no hash-pinned audit trail of *when* a hook was added, only the file's own modification time.

### Pi (Earendil)

Pi does not have a separate hook system in the traditional sense. Its extensibility model is the **extension**: a TypeScript module loaded from `~/.pi/agent/extensions/` or the project extensions directory, which registers event handlers via `pi.on()`. Events include `session_start`, `session_shutdown`, `before_agent_start`, `agent_end`, `tool_call`, `tool_result`, `message_end`, `turn_end`, and others. Extensions run **inside the Pi process** with full OS permissions, and can mutate prompts, block tool calls, and register new tools and commands.

| Dimension | SCORPIOX CODE | Pi |
|-----------|---------------|----|
| Where extensions live | `.scorpiox/hooks/<event>/` script folders | `~/.pi/agent/extensions/` TypeScript modules |
| What a handler is | A standalone script file | A TypeScript function registered via `pi.on()` |
| Execution | Out-of-process (forked) | In-process (same runtime) |
| Language | Shell, PowerShell, Python, batch, native | TypeScript / JavaScript |
| Can block a tool call | Via `sync-` prefix (exit non-zero skips async hooks) | Yes — `tool_call` handlers can return a block |
| Can mutate prompts | No | Yes |
| Build step | None | None (uses `jiti`, no compile step), but requires Node.js |
| Per-event logging | Built-in | Handled by the extension itself |

Pi's model is more powerful for deep integration — an extension can add a new tool, a new slash command, or a new model provider — but it is also a larger commitment: you are writing code in a specific language, inside a specific runtime, with a specific API surface. SCORPIOX CODE's model is deliberately narrower: hooks are scripts, not modules. You cannot add a new tool from a hook, and you cannot mutate the prompt. You *can* log, notify, audit, gate, and react — and you can do it in the language you already use for shell work.

### Hermes (Nous Research)

Hermes has four separate hook systems: **gateway hooks** (a `HOOK.yaml` + `handler.py` pair in `~/.hermes/hooks/<name>/`, loaded once at gateway startup for Telegram/Discord/Slack/WhatsApp/Teams channels), **plugin hooks** (registered via `ctx.register_hook()` inside a plugin), **shell hooks** (declared in a `hooks:` block in `config.yaml`, pointing at shell scripts), and **outbound webhooks** (signed HTTP pushes from `hooks.outbound` in `~/.hermes/config.yaml`). Gateway hooks are trusted-by-placement: dropping the two files into the directory is the opt-in.

| Dimension | SCORPIOX CODE | Hermes |
|-----------|---------------|--------|
| Where hooks live | `.scorpiox/hooks/<event>/` folders | Multiple locations depending on hook type |
| What a hook is | A script file | `HOOK.yaml` + `handler.py`, a plugin function, or a shell script path in YAML |
| Event model | One flat set of lifecycle events | Gateway events, plugin events, shell hook points, and outbound webhooks are separate systems |
| Language | Any supported extension | Python (gateway hooks), any (shell hooks) |
| Can block a tool call | Via `sync-` prefix | Yes — shell `pre_tool_call` hooks can block |
| Outbound webhooks | Not built-in (use an async hook that curls) | First-class (`hooks.outbound` in `config.yaml`) |
| Per-session logging | Built-in | Handled by the hook itself |

Hermes's four-system model reflects its architecture (multi-channel gateway, plugin runtime, shell integration) more than a design preference. SCORPIOX CODE's single-folder model is simpler at the cost of not having first-class webhook signing or per-channel routing — but those are things you can build with a 10-line async hook if you need them.

### Side-by-side summary

| Concern | SCORPIOX CODE | Claude Code | Codex CLI | Pi | Hermes |
|---------|---------------|-------------|-----------|----|--------|
| Config format | Filesystem folders | `settings.json` | `hooks.json` / `config.toml` | TypeScript extensions | YAML + Python pairs |
| Sync/async | Filename prefix | Event-type dependent + `async` flag | `async` flag per handler | In-process, awaited | Per hook type |
| Custom events | Yes (silent no-op) | No | No | Yes (via `pi.on`) | Yes (per system) |
| Trust model | Placement = trust | Trust via config layer | Content-hash review | Load = trust (TS module) | Placement = trust (gateway) |
| Per-session log | Built-in | No | No | No (extension handles) | No (hook handles) |
| Language | `.sh`/`.ps1`/`.py`/`.bat`/native | Shell (or HTTP/MCP) | Shell (or MCP) | TypeScript | Python / shell |
| Onboarding cost | `scorpiox-hook init` | Write JSON | Write JSON + trust review | Write TS module | Write YAML + Python |

---

## When to use what

| You want to... | Use |
|----------------|-----|
| Send a desktop or mobile notification on `api_error` | An **async** hook (`01-notify.sh`) |
| Block the agent from proceeding if a pre-check fails | A **sync** hook (`sync-00-validate.sh`) that exits non-zero on failure |
| Audit every `tool_use` call to a log file | A **sync** hook (so the audit is complete before the turn continues) or an async hook (if you accept eventual consistency) |
| Push a webhook to an external system | An **async** hook that makes the HTTP call |
| Test a hook before deploying it | `scorpiox-hook test <event>` with the built-in sample data |
| Temporarily disable a hook | Rename it with a `_` prefix |
| Add a hook for a custom event you define | Just create the folder — no registration needed |
| See what ran in a specific session | Open `.scorpiox/sessions/<id>/hooks.log` |

---

## Gotchas

- **The 30-second timeout is fixed.** There is no per-hook timeout configuration. A sync hook that runs for more than 30 seconds will be killed. For long-running work, split it into an async hook and let it run in the background.

- **Async hooks are truly fire-and-forget.** If an async hook crashes, the agent does not know. Check the per-session log to confirm it ran.

- **CRLF in shell scripts is auto-fixed**, but the file is modified in place. If your hooks directory is under version control, you will see the line-ending fix as a commit.

- **The `hook_failed` event is agentless.** It fires when a sync hook exits non-zero *outside* of a normal agent run (for example, from `scorpiox-hook emit` in a CI script). During a normal agent run, a sync hook failure is handled by aborting the async phase of the same event; `hook_failed` is for the standalone path.

- **Unknown events do not error.** If you mistype an event name in a folder, SCORPIOX CODE will silently never run it. Double-check event names with `scorpiox-hook events`.

- **Hooks run with the session's working directory.** `SX_CWD` is set to that directory. If your hook needs to access files relative to the project root, use `SX_CWD` rather than assuming the current directory is the project root.

---

## The bottom line

Hook systems exist to answer one question: *when the agent does X, I want Y to happen too.* Every harness answers it, and the answers differ in where the configuration lives, how much ceremony the setup involves, and how much the hook can influence the agent's behavior.

SCORPIOX CODE's answer is deliberately minimal: **a folder, a filename, a script.** The folder name is the event, the filename is the configuration, and the script is the behavior. There is no schema to validate, no build step to run, no trust hash to review, and no plugin runtime to understand. The trade-off is that hooks cannot mutate the agent's behavior mid-run the way a Pi extension or a Claude Code `PreToolUse` hook can — a sync hook can gate, but it cannot rewrite. For the tasks hooks are actually used for in practice — logging, notification, auditing, gating, telemetry — the folder model is the right amount of complexity: enough to do the job, not so much that the configuration becomes the project.
