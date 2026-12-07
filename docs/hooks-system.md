# Event Hooks in SCORPIOX CODE: Folder-Based Automation Architecture

Every agent harness eventually gets asked the same question: can I make something happen when the agent starts, finishes, calls a tool, or hits an error? Notifications, validation gates, usage counters, deploy triggers — the list never ends. Harnesses answer this question in two ways: a JSON config file full of shell commands, or an extension API you have to write code against. SCORPIOX CODE picks a third way: **a folder is the configuration**. You create `.scorpiox/hooks/<event>/` and drop a script in it, and the hook runs. No config file, no plugin manifest, no library to link against.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** drop an executable script into `.scorpiox/hooks/<event>/` and it runs, with four arguments and four environment variables, every time that lifecycle event fires — naming the file `sync-` makes it a blocking gate, everything else is fire-and-forget.

---

## Why folder-based

Hooks fail in practice for boring reasons: the config key is misspelled, the JSON syntax is broken, the script was never made executable. SCORPIOX CODE's answer is to remove the configuration layer entirely:

- **The filesystem is the interface.** Creating a folder enables the event. Deleting it disables the event. There is no key to typo.
- **Scripts are just scripts.** A hook is a `.sh`, `.ps1`, `.py`, `.bat`, or any executable file — the same script you would write for cron runs identically as a hook. Nothing is sandboxed into a special API.
- **Zero dependencies.** The hook runtime is a single standalone executable, `scorpiox-hook`, shipped next to the main binary. Nothing to install, nothing to compile into your project.
- **Instantly reversible.** Version control your hooks by version-controlling a folder. To pause a hook, rename it with a `_` prefix; to try something, use `git clean`.

If a harness plugin system gives you capabilities, folder hooks give you observability and control — which is what most automation actually needs.

---

## The event folders

Run `scorpiox-hook init` once and you get one directory per lifecycle event under `.scorpiox/hooks/`:

```
.scorpiox/
└── hooks/
    ├── session_start/
    │   ├── sync-01-validate-env.sh    (sync: blocks, exit code checked)
    │   └── 02-desktop-notify.sh       (async: fire-and-forget)
    ├── tool_use/
    │   └── log-tool-use.py
    └── logs/                          (fallback log location)
```

The known events:

| Event | Fires when |
|-------|-----------|
| `session_start` | A new session begins |
| `session_end` | The session ends gracefully |
| `session_clear` | The user runs `/clear` |
| `user_message` | The user sends a message |
| `agent_run_start` | The agent begins processing |
| `agent_complete` | The agent finishes a run |
| `agent_idle` | The agent has fully stopped and is waiting for input at the prompt |
| `subagent_complete` | A sub-agent finishes a run |
| `agent_cancelled` | The user cancels the agent |
| `tool_use` | A tool invocation |
| `mcp_call` | An MCP server tool call |
| `api_response` | An API response is received (includes token counts) |
| `api_error` | An API error occurs |
| `api_retry_wait` | The agent is waiting to resend after a transient API error |
| `api_retry_resume` | The agent is resending after a retry wait |
| `api_retry_exhausted` | Retries are used up and the loop stops |
| `compact` | The conversation is compacted |
| `hook_failed` | A hook exited non-zero |

Unknown event names are accepted too: `scorpiox-hook install my-event script.sh` creates the folder on demand, so you can define your own events and fire them from your own scripts with `scorpiox-hook emit`.

Run `scorpiox-hook events` for this table on your machine, and `scorpiox-hook list` to see which hooks are installed and whether each is sync or async.

---

## What the file name means

Two characters of file naming carry all the policy:

| Name pattern | Meaning |
|--------------|---------|
| `01-notify.sh` | Async hook — fires in the background, agent does not wait |
| `sync-01-validate.sh` | Sync hook — blocks until the script exits; exit code is checked |
| `_draft.sh` | Disabled — any `_` prefix skips the script |
| `.hidden.sh` | Disabled — any `.` prefix skips the script |

Hooks within an event run in sorted name order, so `01-`, `02-`, `03-` prefixes give you a deterministic pipeline.

**Execution order per event:** sync hooks run first, sorted, one after another, blocking. If any sync hook exits non-zero, the event aborts and no async hooks for that event run — your validation gate genuinely gates. Async hooks then launch in parallel, detached from the agent.

---

## Arguments and environment variables

Every hook receives the same four positional arguments:

| Argument | Value | Example |
|----------|-------|---------|
| `$1` | Event name | `session_start` |
| `$2` | Session ID | `2026_02_10_cool_newton` (or `none`) |
| `$3` | ISO timestamp | `2026-02-10T20:12:59Z` |
| `$4` | JSON data payload | `{"model":"opus"}` (or `{}`) |

And four environment variables: `SX_CWD` (working directory), `SX_HOOKS_DIR` (the hooks root), `SX_EVENT` (event name), `SX_SESSION_ID` (session ID).

The JSON payload carries useful context per event — for example `api_response` delivers `{"in_tokens":3721,"out_tokens":331,"stop_reason":"end_turn",...}`, `tool_use` delivers `{"tool":"Bash","id":"toolu_01abc"}`, and `api_retry_wait` delivers the HTTP code, attempt count, and delay. A usage-metering hook is a three-line script:

```sh
#!/bin/sh
# .scorpiox/hooks/api_response/01-count-tokens.sh
tokens=$(echo "$4" | python3 -c 'import json,sys; d=json.load(sys.stdin); print(d.get("in_tokens",0)+d.get("out_tokens",0))')
echo "session $2 used $tokens tokens" >> /var/log/sx-usage.log
```

Scripts are executed directly — there is no shell interpolation of the payload, so data containing quotes, spaces, or `$` cannot inject commands. `.sh` files with Windows CRLF line endings are fixed automatically before execution.

---

## Script types

| Extension | How it runs |
|-----------|-------------|
| `.sh` | `/bin/sh <script> <args>` (auto-fixes CRLF endings) |
| `.ps1` | `pwsh -NoProfile -File <script> <args>` |
| `.py` | `python3 <script> <args>` |
| `.bat` / `.cmd` | `cmd.exe /c <script> <args>` (Windows only) |
| Other | Executed directly; on Unix it must carry a shebang and the executable bit |

Mixed-language hook sets are normal in practice: a shell script for notifications, a Python script for structured logging, a PowerShell script on Windows machines.

---

## Managing hooks: the scorpiox-hook CLI

`scorpiox-hook` is a standalone executable shipped next to SCORPIOX CODE. The agent fires events for you automatically; you use the CLI to build and debug:

```sh
scorpiox-hook init                        # scaffold every event folder
scorpiox-hook events                      # list events with sample payloads
scorpiox-hook list [--event session_start]  # show installed hooks and status
scorpiox-hook test tool_use               # dry-run with real sample data
scorpiox-hook emit agent_idle             # fire an event by hand
scorpiox-hook install session_start ./my-gate.sh --sync  # install as a gate
```

`scorpiox-hook test <event> [hook_name]` is the one to reach for first: it runs your hook with the documented sample payload for that event, synchronously, and shows you stdout, the exit code, and the duration — so you debug against realistic data instead of waiting for a real session to trip the hook.

---

## Logging

Every hook execution is logged with a start banner, the script's full output, and an exit line with the code and duration:

```
═══ [2026-02-10 20:12:59] session_start/01-validate (sync) ═══
...script output...
── EXIT=0 (0.14s) ──
```

Logs are per session: `.scorpiox/sessions/<session-id>/hooks.log`. If there is no session context, they fall back to `.scorpiox/hooks/logs/hook.log`. Sync hook output is also echoed to the console; async hook output goes only to the log, since nobody is waiting for it.

---

## Turning hooks off

Hooks are enabled by default and controlled by one setting in `scorpiox-env.txt`:

```ini
HOOKS_ENABLED=1     # 0 disables all hook execution
HOOKS_TIMEOUT=30    # sync hook timeout in seconds
```

A failed sync `session_start` hook also emits a `hook_failed` event with the exit code, so a broken gate is itself observable.

---

## How other harnesses do hooks

Every major agent harness has hooks or a comparable extension point, but most make you configure them in a JSON file and route execution through a managed process. SCORPIOX CODE's folder model trades plugin power for a much smaller surface:

| Harness | Configuration | What you write | Blocking gates | Observability |
|---------|---------------|----------------|----------------|---------------|
| **SCORPIOX CODE** | Filesystem: `.scorpiox/hooks/<event>/` folders | Any script (`.sh`, `.ps1`, `.py`, `.bat`); naming carries sync/async policy | Yes — `sync-` prefix, exit code aborts the event | Per-session `hooks.log` with output, exit code, duration |
| **Claude Code** | JSON settings file with matcher rules | Shell commands declared per event (PreToolUse, PostToolUse, Stop, and others) | Yes — exit code 2 blocks the action | Stdout/stderr handling per hook; no per-session hook log |
| **Codex CLI** | TOML config | Configured commands tied to lifecycle points | Limited | Minimal; mostly terminal output |
| **Pi** | Extension code in a package | Actual code modules that subscribe to lifecycle events | Depends on what you write | Whatever you log yourself |
| **Hermes** | Profile-bound configuration | Harness-specific extension wiring | Depends on profile | Minimal |

The honest differences:

- **A folder beats a config file.** Claude Code and Codex hooks live in JSON/TOML with matchers and inline command strings — powerful, but every hook is one more syntax error waiting to happen, and there is no way to see "what hooks does this project have" without parsing config. Here, `ls .scorpiox/hooks/` is the answer, and the folder can live in the repo you already version.
- **Policy in the filename, not in a schema.** One prefix (`sync-`) decides whether a hook gates the agent, and `_` decides whether it is off. No matcher DSL to learn.
- **Language-agnostic by construction.** A hook is a file with an extension; the runtime picks the right interpreter. Plugin systems, by contrast, tend to push you toward their host language.
- **Scripts, not APIs.** Pi-style extension surfaces give you richer hooks at the cost of writing code against a framework. With folder hooks, the script you write is a plain process: it can call any binary, any API, any file — and it works the same whether SCORPIOX CODE fired it or you did.
- **Sample-data testing built in.** `scorpiox-hook test <event>` replays the real payload shape for every event; the other harnesses generally mean re-triggering the actual lifecycle to debug.

If you need to *change what the agent can do*, look at MCP servers and sub-agents — hooks are for observing and gating what it does, and for that they try to be the least machinery in the room.

---

## Related pages

- [Skills in SCORPIOX CODE](skills-system.md) — skills shape what the agent knows; hooks react to what the agent does. Both are plain files on disk.
- [MCP servers](mcp.md) — when gating and observing is not enough and you need new tools, MCP is the extension point.
- [Scheduled callbacks](callbacks.md) — timers that wake the agent; the complement to hooks, which wake your scripts.
- [Configuration and profiles](scorpiox-env.md) — where `HOOKS_ENABLED` and `HOOKS_TIMEOUT` live.