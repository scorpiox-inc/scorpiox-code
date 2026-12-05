# Managing Agent Sessions with scorpiox-tmux

One agent is a chat window. Ten agents is an operations problem: which ones are running, which are stuck, which one needs a correction, and where is each one actually executing?

**`scorpiox-tmux`** is the SCORPIOX CODE agent session manager. It is a single native binary that gives you a full-screen dashboard (TUI) plus a headless CLI over every agent session on the machine — start, attach, watch, send input, restart, kill — and it decides how each session is isolated: a kernel-namespaced container, a podman container, a WSL distro, or plain native. Every session is an ordinary terminal underneath, so anything you can type into a terminal you can drive from the dashboard, the CLI, or automation.

Docs for SCORPIOX CODE @ `abaad58`.

> **The whole idea in one line:** one small binary that starts, watches, and steers every SCORPIOX CODE agent session — with a live TUI dashboard for humans and the same commands headless for scripts.

---

## The dashboard

Run it with no arguments:

```bash
scorpiox-tmux
```

The dashboard shows every active session — name, how long it has been running, whether it is attached, and which git worktree it lives in — refreshed every few seconds. Type a slash command at the `>` prompt; Tab autocompletes both commands and arguments (project names for `/new`, launch modes for the second argument). `Ctrl-C` or `/quit` exits.

### Slash commands

| Command | What it does |
|---|---|
| `/new <project[:session]> [mode] [@branch]` | Start a new session. The session name defaults to the project name; use the `project:session` form to run a named sub-session against the same project |
| `/enter <project[:session]> [mode] [@branch]` | Create the session if it does not exist, then attach — otherwise just attach |
| `/resume <session>` | Attach to a running session. Detach and you are back in the dashboard |
| `/restart <session> [mode] [@branch]` | Kill and recreate the session, preserving its worktree, directory, and active profile |
| `/kill <session>` | Kill a session |
| `/list` | Force a refresh of the session list |
| `/peek <session>` | One-shot snapshot of a session's visible terminal |
| `/watch <session>` | Live view that re-polls the terminal about once a second; press `ESC` to return to the dashboard |
| `/send <session> <command>` | Type a command into a session (delivered as keystrokes plus Enter) |
| `/projects` | Load and list the projects available under your configured base paths |
| `/clear` | Clear the status line and return to the dashboard |
| `/quit`, `/exit` | Quit the dashboard |

### Naming: project, session, directory

`/new myapp` creates a session named `myapp` running in the `myapp` project directory. `/new myapp:fix-bug` creates a session named `fix-bug` against the same project — and because the session name differs from the project name, it gets its own **git worktree**, so two agents can work on the same repo without colliding. Worktrees land under `<project parent>/.worktrees/<project>-<session>` by default (override with `TMUX_WORKTREE_BASE`). If worktree creation fails on a git repo, the manager refuses to start rather than silently sharing the main checkout; `--allow-main` opts back in explicitly.

A target that starts with `/`, `~`, `.\`, or a drive letter is a **direct directory** — the session runs the agent in that folder exactly as it is, with no worktree created:

```bash
/new /tmp/scratch:s1        # session "s1" in /tmp/scratch
```

The `@branch` suffix selects which SCORPIOX CODE build the session downloads and runs: `/new myapp podman@main` or `/new myapp @yyjson`.

---

## How a session chooses where it runs

Every session runs in a **launch mode**. Pick it explicitly, or let the configured default decide:

| Mode | What it is | Notes |
|---|---|---|
| `unshare` | The SCORPIOX CODE native container runtime, `scorpiox-unshare` | Default on Linux. The second argument can also be an image name (for example `/new myapp desktopx11-latest`), which selects this mode with that image |
| `podman` | A podman container | Image, registry, TLS, and extra arguments all come from `TMUX_PODMAN_*` keys |
| `wsl` | A WSL distro | Windows; distro from the second argument or `TMUX_DEFAULT_DISTRO` |
| `native` | No container at all — the agent just runs in the project directory | The default on plain Windows and macOS, where namespaces and WSL may not exist |

The default comes from `TMUX_LAUNCH_MODE` in `scorpiox-env.txt`; on Windows and macOS a shipped `unshare` default is ignored in favour of `native`, because there is no `scorpiox-unshare` there. Each session is also tagged with its own name (`SCORPIOX_TMUX_SESSION`) so other tools can tell sessions apart. See [Configuration and Profiles](scorpiox-env.md) for the config file itself, and the [unshare runtime](unshare.md) page for how the default container works.

Sessions run **locally or over SSH**. With `TMUX_MODE=remote` and `TMUX_REMOTE_HOST` set, session commands execute on the remote machine — the dashboard works fine from a laptop or a phone over SSH. `TMUX_MODE=local` (the other supported value) keeps everything on this machine.

---

## Two backends, one interface

The manager talks to a session backend, and there are two:

- **`sxmux`** — the native SCORPIOX CODE multiplexer (`scorpiox-multiplexer`). Cross-platform, including Windows, where it is the only backend.
- **`tmux`** — the classic tmux binary, on Unix.

Selection is automatic: on Windows it is always `sxmux`; on Unix, the backend is whatever `TMUX_BACKEND` says, then `sxmux` if `TMUX_MODE=local`, then `tmux` if it is installed, and `sxmux` otherwise. Every dashboard command, CLI flag, and automation hook works identically on either backend.

---

## The CLI: same powers, no screen

Every dashboard capability has a headless equivalent — perfect for scripts, cron, SSH one-liners, and other agents driving agents:

```bash
scorpiox-tmux --list [--output-json]              # list sessions
scorpiox-tmux --new <project> [--mode M] [--branch B] [--name S]   # start
scorpiox-tmux --enter <project> [--mode M]        # start or resume, then attach
scorpiox-tmux --resume <session>                  # attach
scorpiox-tmux --restart <session> [--mode M]      # kill + recreate
scorpiox-tmux --kill <session>                    # kill
scorpiox-tmux --peek <session> [--output-json]    # one-shot screen capture
scorpiox-tmux --watch <session>                   # full pane with scrollback
scorpiox-tmux --send <session> <message>          # type into a session
scorpiox-tmux --projects                          # list available projects
```

Notes that matter in practice:

- `--new myapp --name fix-bug` is the CLI spelling of `/new myapp:fix-bug` — a named sub-session gets its own worktree.
- `-m/--model` sets the AI model for the session (for example `-m sonnet`).
- `--peek`/`--watch` take `--output-json` for machine-readable output.
- Dots in session names become underscores automatically (tmux does the same), so name lookups stay consistent.

### Running an arbitrary command in a session

`--new` doubles as a job runner: give it a name and a `--cmd`, and the manager creates a session that runs your command:

```bash
scorpiox-tmux --new myjob --cmd "cd ~/proj && make test" \
  --env KEY=VALUE --on-exit keep --wait --timeout 600 --output-json
```

- `--env KEY=VALUE` (repeatable) exports variables before the command runs.
- `--on-exit keep|kill|banner` decides what happens when the command finishes: drop to a shell (keep, the default), kill the session (kill), or print a finish banner with the exit time and then drop to a shell (banner).
- `--wait` blocks until the command finishes — with `--timeout N` bounding how long.
- `--harness NAME` tags the session so automation can find it by harness name.

This is the hook SCORPIOX BOT and other automation use to launch and supervise agent work; see the [SCORPIOX BOT](scorpiox-bot.md) page for the fleet view built on top of the same sessions.

---

## Configuration reference

Everything above is driven by `TMUX_` keys in `scorpiox-env.txt` (all optional — unset means the shipped default):

| Key | Purpose |
|---|---|
| `TMUX_MODE` | `local` or `remote` (default) — where sessions execute |
| `TMUX_REMOTE_HOST` | SSH target when running in remote mode |
| `TMUX_REMOTE_BASE` | Where project repositories live (semicolon-separated for several roots) |
| `TMUX_WORKTREE_BASE` | Where session worktrees are created |
| `TMUX_BACKEND` | Force `tmux` or `sxmux` (Unix only; ignored on Windows) |
| `TMUX_LAUNCH_MODE` | Default launch mode: `unshare`, `podman`, `wsl`, or `native` |
| `TMUX_DEFAULT_DISTRO` | Default distro/image for `unshare` and `wsl` modes |
| `TMUX_PODMAN_IMAGE`, `TMUX_PODMAN_REGISTRY`, `TMUX_PODMAN_TLS_VERIFY`, `TMUX_PODMAN_VOLUME_MOUNT`, `TMUX_PODMAN_EXTRA_ARGS` | Podman image plumbing |
| `TMUX_BIND_HOST_BINS`, `TMUX_BIND_USER_CONFIG`, `TMUX_BIND_TOOLS`, `TMUX_TOOLS_PATH` | What gets bind-mounted into containers |
| `SXMUX_RUNTIME_DIR` | Session registry directory for the `sxmux` backend — must be machine-wide on Windows, since a per-logon temp dir makes sessions invisible to services |

On Windows, the effective value of every setting is visible with `scorpiox-config --json`.

---

## Related pages

- [Configuration and Profiles](scorpiox-env.md) — the `scorpiox-env.txt` cascade and named profiles a session can be started with.
- [Native Linux Container Runtime](unshare.md) — the `scorpiox-unshare` runtime that powers the default `unshare` launch mode.
- [SCORPIOX BOT](scorpiox-bot.md) — turning these sessions into a remotely controllable fleet over HTTP.
- [MCP](mcp.md) — connecting SCORPIOX CODE to remote tool servers.