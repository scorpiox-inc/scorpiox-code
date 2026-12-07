# Sub-Agents and Agent Swarms: Launching, Peeking, and Orchestrating Parallel Agents

One agent is great at one task. Real work rarely is one task: an API refactor, a test sweep, and a docs pass can all run at the same time if each gets its own agent. SCORPIOX CODE ships a built-in skill, `preferred-sub-agents`, that teaches the agent exactly how to spawn **sub-agents** — additional SCORPIOX CODE or third-party harness sessions running in parallel — using `scorpiox-multiplexer` as the terminal multiplexer, with a `tmux` fallback on Unix. Once they are running, you need to peek at them without attaching, tell them what to do, keep them from clobbering each other's files, and clean up after. This page covers all of it.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** spawn one detached, tagged terminal session per sub-agent, drive it with literal `send-keys` plus `Enter`, tag every session so SCORPIOX BOT can route it, and isolate parallel workers with worktrees or disjoint repo ownership.

---

## How it works: the built-in `preferred-sub-agents` skill

`preferred-sub-agents` is one of SCORPIOX CODE's built-in skills — instructions that ship with the binary and load on demand, exactly when the agent decides it needs them. For skills generally, see [Skills in SCORPIOX CODE](skills-system.md). What the skill does is turn your assistant into an *orchestrator*: when a task benefits from parallel workers, it can

1. create a **detached `scorpiox-multiplexer` session** per worker,
2. **tag** each session with metadata (`@role`, `@task`, `@harness`, `@bot_harness`),
3. launch an agent harness inside it — SCORPIOX CODE's own `sx`, or an official third-party CLI (`agy`, `codex`, `claude`, `opencode`, `grok`),
4. send tasks, peek at progress, and clean up.

There are three deployment tiers, and none of the first two require any containers:

- **Tier 1 — zero-container local (default).** `scorpiox-multiplexer` works identically on Windows (ConPTY + PowerShell), macOS, and Linux, for both `sx` and third-party CLIs. No Docker, Podman, WSL, or VM needed.
- **Tier 2 — env-isolated multi-account.** Several harnesses support per-account home/config directories via environment variables (`CODEX_HOME`, `CLAUDE_CONFIG_DIR`, or `sx -e ACTIVE_PROFILE=<name>`), so one machine can host several accounts, each in its own multiplexer session.
- **Tier 3 — optional Linux containers.** For full filesystem/HOME isolation of CLIs that keep credentials under `$HOME`, the Linux-only `scorpiox-unshare` skill provides unprivileged containers. See the [containers and unshare documentation](../abaad58/en/unshare.md).

## Launching a sub-agent

### Create a wide, detached session

Create the session detached, in the worker's working directory, and make it wide — the default `80x24` size wraps terminal UI output:

```bash
scorpiox-multiplexer new -s sub-worker1 -d -c /path/to/repo -x 160 -y 48
```

On Windows (PowerShell), the command is the same with a Windows path:

```powershell
scorpiox-multiplexer new -s sub-worker1 -d -c C:\path\to\repo -x 160 -y 48
```

### Tag the session

Tagging turns `ls --json` into an instant status board and lets SCORPIOX BOT route each session to its dedicated harness UI:

```bash
scorpiox-multiplexer set-option -t sub-worker1 @role researcher
scorpiox-multiplexer set-option -t sub-worker1 @harness sx
scorpiox-multiplexer set-option -t sub-worker1 @bot_harness scorpiox
```

The `@bot_harness` value names the UI to route to: `scorpiox`, `agy`, `codex`, `claude`, `opencode`, or `grok`.

On PowerShell, quote the `@option` names so PowerShell does not parse `@` as a splatting operator:

```powershell
scorpiox-multiplexer set-option -t sub-worker1 "@role" researcher
scorpiox-multiplexer set-option -t sub-worker1 "@harness" sx
scorpiox-multiplexer set-option -t sub-worker1 "@bot_harness" scorpiox
```

### Start the agent

Always launch the harness with a **two-step literal send**: send the command text, then send `Enter` as a separate call. Never pass compound shell commands as a positional argument to `new` — on Windows the process API skips the shell and caps command length.

Start SCORPIOX CODE with a config profile:

```bash
scorpiox-multiplexer send-keys -t sub-worker1 -l "sx -e ACTIVE_PROFILE=<profile>"
scorpiox-multiplexer send-keys -t sub-worker1 Enter
```

Or start a third-party harness (matching the `@bot_harness` tag you set):

```bash
scorpiox-multiplexer send-keys -t sub-worker1 -l "codex --dangerously-bypass-approvals-and-sandbox"
scorpiox-multiplexer send-keys -t sub-worker1 Enter
```

Before sending any task, verify the agent booted and is idle at its prompt:

```bash
scorpiox-multiplexer capturep -t sub-worker1 -p
```

## Choosing what each worker runs: profiles and harnesses

### SCORPIOX CODE with profiles

`sx` is the preferred first-party harness. Which provider, model, and credentials it uses is decided by a **config profile** — a `<name>.txt` file in your `scorpiox-env` folder. Profiles are covered in depth in [Configuration and Profiles](scorpiox-env.md); for sub-agents there are two ways to set one:

- **At launch:** `sx -e ACTIVE_PROFILE=<name>` picks the profile for that session only.
- **Live, after launch:** send `/use <name>` to an idle session. `/use` opens an argument-completion dropdown, so send **two `Enter`s** — the first accepts the completion, the second executes:

```bash
scorpiox-multiplexer send-keys -t sub-worker1 -l "/use <profile>"
scorpiox-multiplexer send-keys -t sub-worker1 Enter
scorpiox-multiplexer send-keys -t sub-worker1 Enter
```

Then peek and verify `Profile '<profile>' (session):` appears. To see which profiles exist, list the `scorpiox-env` folder (`ls ~/.claude/scorpiox-env/` on Unix, `Get-ChildItem "$env:USERPROFILE\.claude\scorpiox-env" -Name` on Windows) and check the current one with `scorpiox-config --get ACTIVE_PROFILE`. Don't move a sub-agent onto a paid or expensive profile without approval.

### Third-party harnesses

Use an official CLI — `agy`, `codex`, `claude`, `opencode`, `grok` — whenever you are asked to, or when a task should consume that vendor's native subscription quota rather than your API keys. Each harness has its own login flow and flags; the preferred-harness skills for `agy`, `codex`, `claude`, and the browser cover those details.

## Sending tasks

Two rules cover nearly everything:

- Always pass text with `-l` (literal), and send `Enter` as a separate call.
- **Never send `C-m`** — it would be typed literally. Use `Enter`. A normal prompt needs one `Enter`.

For a short prompt:

```bash
scorpiox-multiplexer send-keys -t sub-worker1 -l "Audit src/auth.c for race conditions and summarize findings."
scorpiox-multiplexer send-keys -t sub-worker1 Enter
```

For real work, use a **task file**: write a self-contained brief (goal, context, constraints, owned repos or paths, exact report path) to a file, then send a one-line pointer. This avoids PTY escaping and line-wrapping issues entirely:

```bash
scorpiox-multiplexer send-keys -t sub-worker1 -l "Read /tmp/task-worker1.md and complete it. Write your report to /tmp/report-worker1.md."
scorpiox-multiplexer send-keys -t sub-worker1 Enter
```

## Peeking and monitoring

```bash
# List all sessions and their @options as JSON
scorpiox-multiplexer ls --json

# Peek the current screen (add -S -100 for scrollback, -J to trim blank lines)
scorpiox-multiplexer capturep -t sub-worker1 -p
```

Two habits keep a swarm healthy:

- **Do not interrupt working agents.** If the screen shows `Thinking...`, `Working...`, `Retrying...`, `esc to cancel`, or an active tool call, leave the session alone. Only send input when it is idle at the prompt.
- **Guard login screens.** Always `capturep` before typing into a session. If it shows an OAuth, device-auth, or sign-in prompt (`Select login method`, `not signed in`, `authorization code`, `device code`, `Sign in`), do not type anything into it — stray keystrokes can abort the OAuth flow or log out an active token. Wait for authentication to finish.

For periodic checks, do not block with `sleep` loops: schedule a callback (for example every 60–240 seconds) that wakes the orchestrator, peeks, and continues. See the [callbacks documentation](../abaad58/en/callbacks.md).

## Running a multi-agent swarm

When fanning out several sub-agents at once, four rules make the difference between a swarm and a pile-up:

1. **Isolate edits.** Give each editing worker its own checkout. Prefer `git worktree` — `git worktree add ../repo-worker1 -b worker1` — whenever two workers need to edit the same repository concurrently; read-only research workers can share the directory. If workers share one real workspace instead, every task brief must name its owned repo or path prefix explicitly, and parallel workers must own **strictly disjoint** paths so they never clobber each other's files or git index. (SCORPIOX CODE's own session manager also isolates named sessions automatically — see [Managing Agent Sessions with scorpiox-tmux](../abaad58/en/scorpiox-tmux.md) and [Isolated Git Worktrees for Parallel Agent Sessions](../655c38f/en/git-worktrees.md).)
2. **Name and tag every session.** Use a consistent prefix (`sub-api`, `sub-ui`, `sub-tests`) and tag with `@role`, `@task`, `@harness`, and `@bot_harness`, so `ls --json` is a live swarm status board and SCORPIOX BOT routes each session to its UI.
3. **One dedicated report file per worker.** Each worker writes to its own path (e.g. `/tmp/swarm-<role>-report.md`) and stops when done.
4. **Fan out, then wait.** Spawn all workers first, schedule a callback check, inspect outputs and diffs once they are idle, synthesize, and clean up.

Two more orchestration rules worth knowing:

- **One resident session per harness.** Keep one default session named after the harness (`sx`, `agy`, `codex`, `claude`) and spawn secondaries (`agy-2`, `codex-2`, `claude-2`) on demand only when there is quota headroom.
- **Know when to `/clear`.** Always send `/clear` before dispatching a *new, unrelated* task to an idle resident session — it prevents stale context and wasted tokens. But **never** send `/clear` during a quota pause, rate-limit backoff, or transient network error: that wipes a conversation that simply needs to resume.

Never check quota or models by typing `/usage`, `/status`, or `/model` into a working session. Spawn a short-lived throwaway session (`usage-poll-$$` on Unix, `usage-poll-$PID` on PowerShell), inspect it, and kill it unconditionally when done.

## Fallback: tmux on Unix

`scorpiox-multiplexer` is preferred and cross-platform — it works on Windows (ConPTY + PowerShell), macOS, and Linux, and auto-starts its daemon on first use. If it is not installed on Linux or macOS, `tmux` covers the same workflow:

| Action | `scorpiox-multiplexer` (preferred) | `tmux` (fallback) |
|---|---|---|
| Create | `scorpiox-multiplexer new -s <n> -d -c <dir> -x 160 -y 48` | `tmux new-session -d -s <n> -c <dir> -x 160 -y 48` |
| List | `scorpiox-multiplexer ls --json` | `tmux list-sessions` |
| Send text | `scorpiox-multiplexer send-keys -t <n> -l "<txt>"` + `Enter` | `tmux send-keys -t <n> -l "<txt>"` + `Enter` |
| Peek | `scorpiox-multiplexer capturep -t <n> -p` | `tmux capture-pane -t <n> -p` |
| Kill | `scorpiox-multiplexer kill -t <n>` | `tmux kill-session -t <n>` |

## Cleaning up safely

- **Never kill your own session.** Check `$SXMUX_SESSION` (or `$env:SXMUX_SESSION` on Windows, `$TMUX` under tmux) before killing anything.
- Keep the default resident sessions unless you are recovering a broken terminal UI; close secondary (`<vendor>-2`) and ephemeral (`usage-poll-*`, `models-poll-*`) sessions when done.
- Confirm the worker has finished and its report or commits are saved before terminating — optionally send `C-c` or `/exit` first, then `scorpiox-multiplexer kill -t sub-worker1`.

## Opting out or overriding the skill

Have your own sub-agent workflow? You can disable or replace the built-in skill without patching anything:

- **Disable per project (git-tracked):** add `SKILL_PREFERRED_SUB_AGENTS=0` to `<project>/.claude/scorpiox-env.txt` (or `<project>/.scorpiox/scorpiox-env.txt`).
- **Disable per user, profile, or run:** add `SKILL_PREFERRED_SUB_AGENTS=0` to `~/.claude/scorpiox-env.txt` or a profile `.txt`, or start a single run with `sx -e SKILL_PREFERRED_SUB_AGENTS=0`.
- **Override the instructions:** create `.claude/skills/preferred-sub-agents/SKILL.md` in the project, or `~/.claude/skills/preferred-sub-agents/SKILL.md` for just yourself — project and user skills take priority over built-ins, exactly as described in [Skills in SCORPIOX CODE](skills-system.md).

---

## Related pages

- [Skills in SCORPIOX CODE](skills-system.md) — how built-in skills like `preferred-sub-agents` load on demand, and how to override or disable them.
- [Configuration and Profiles](scorpiox-env.md) — the `scorpiox-env.txt` cascade, `ACTIVE_PROFILE`, and live switching with `/use`.
- [Managing Agent Sessions with scorpiox-tmux](../abaad58/en/scorpiox-tmux.md) — SCORPIOX CODE's own session dashboard for starting, peeking at, and killing agent sessions.
- [Isolated Git Worktrees for Parallel Agent Sessions](../655c38f/en/git-worktrees.md) — why parallel workers on one repo need their own checkouts, and how sessions get them automatically.
- [Bot VNC](bot-vnc.md) — viewing the desktops of the sessions you orchestrate here.