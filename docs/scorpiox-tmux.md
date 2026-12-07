# Managing Agent Sessions with scorpiox-tmux

SCORPIOX CODE's **Mission Control** — `scorpiox-tmux` — is the agent session manager. It runs several SCORPIOX CODE agents side by side, each in its own terminal session, and gives you two ways to drive them: a full-screen TUI you get by running `scorpiox-tmux` with no arguments, and a plain CLI for scripts, SSH from a phone, and automation.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** every agent runs in its own named session; you start, watch, talk to, and stop sessions from a TUI or with one-line commands, and each session picks its own isolation mode and project directory.

---

## The two faces of scorpiox-tmux

| You want... | Do this |
|-------------|---------|
| A browsable, interactive control panel | Run `scorpiox-tmux` with no arguments to launch the TUI |
| A quick command from a shell or script | Use the headless flags: `--list`, `--new`, `--send`, and so on |
| Machine-readable output for automation | Add `--output-json` to `--list`, `--new`, `--peek`, `--watch`, or a `--cmd` run |

Both faces talk to the same session manager, so a session you create from the CLI shows up in the TUI and vice versa. On Windows, sessions are handled by the native `scorpiox-multiplexer` backend; on Unix you can use either the tmux backend or the native one (see "Configuration" below).

---

## Session lifecycle

### Start: `/new` or `--new`

A new session is always tied to a project. The session gets its own working copy (a per-session git worktree), so two agents on the same repository never collide.

```
scorpiox-tmux --new myproject                 # session named after the project
scorpiox-tmux --new myproject --name fix-bug  # explicit session name
scorpiox-tmux --new myproject -m sonnet       # choose the model: opus, sonnet, or haiku
```

In the TUI, the same thing is `/new <project>[:session] [mode] [@branch]` — for example `/new myproject:fix-bug`, which starts a session called `fix-bug` in the `myproject` checkout.

You can also point a session at any plain folder with no git involved:

```
scorpiox-tmux --new /tmp/scratch            # session named "scratch"
scorpiox-tmux --new /tmp/scratch --name s1  # custom name
scorpiox-tmux --new D:\work\app             # Windows paths work too
```

**Named sessions and the main checkout.** If a session's worktree cannot be created, SCORPIOX CODE normally aborts rather than quietly running the agent on the main checkout — that would collide with anything else working there. Pass `--allow-main` to opt back in explicitly.

**Branch.** The `--branch` (or `@branch` in the TUI) name selects which SCORPIOX CODE build the session deploys; the default is `sx`. Example: `--new myproject --branch yyjson`.

### Resume: `/resume` or `--resume`

Attach to a session that is already running:

```
scorpiox-tmux --resume fix-bug
```

`--attach` is accepted as an alias. In the TUI, `/resume <session>` does the same.

### Enter: `/enter` or `--enter`

`--enter` is "start or resume": if the session exists it attaches to it, otherwise it creates it first. It takes the same options as `--new` (`--name`, `--mode`, `--branch`, `-m`). Use it in scripts when you want one command that works whether or not the session is up.

### Restart: `/restart` or `--restart`

Kills the session and recreates it, optionally with a new mode or branch:

```
scorpiox-tmux --restart fix-bug --branch main
```

Use this when an agent is wedged or you want a fresh start with different settings.

### Kill: `/kill` or `--kill`

Stops a session for good:

```
scorpiox-tmux --kill fix-bug
```

### List: `/list` or `--list`

See what is running:

```
scorpiox-tmux --list
scorpiox-tmux --list --output-json   # for scripts
```

---

## Watching and interacting

- **Peek** takes a snapshot of what is currently on screen: `scorpiox-tmux --peek fix-bug` (TUI: `/peek fix-bug`). Add `--output-json` for machine-readable output.
- **Watch** captures the full pane including scrollback history, so you can read everything the agent has produced: `--watch fix-bug`.
- **Send** types into a running session — useful for answering a question or changing direction without attaching: `scorpiox-tmux --send fix-bug "run the tests again"`. All arguments after the session name are joined into one message.

---

## Projects: `/projects`

Not sure what checkouts the manager can see? `scorpiox-tmux --projects` lists the projects it found. Project discovery is driven by `TMUX_REMOTE_BASE` (see below); when that key is unset, SCORPIOX CODE auto-detects `/codebases` (or `C:\codebases` on Windows) and then `~/codebases` (or `%USERPROFILE%\codebases`).

---

## How a session chooses where and how it runs

Every session has two decisions baked in at creation time:

**Where** — `TMUX_MODE` picks between:

- `local`: the session runs on this machine.
- `remote`: the session is created on a remote host over SSH (set `TMUX_REMOTE_HOST`). This is what makes Mission Control work from a small box or a phone while the agents run on a bigger machine.

**How** — `TMUX_LAUNCH_MODE` picks the isolation for the agent process:

| Launch mode | What it does |
|-------------|--------------|
| `unshare` (default) | Runs the agent in a lightweight Linux container via `scorpiox-unshare` |
| `podman` | Runs the agent in a Podman container (image from `TMUX_PODMAN_IMAGE`) |
| `wsl` | Runs the agent inside WSL (Windows) |
| `native` | No container at all — the agent runs directly in its project directory. This is the default and only mode on a plain Windows box |

You can override the mode per session: `/new myproject podman` or `--new myproject --mode unshare` in the CLI. Container images are configurable too — `TMUX_DEFAULT_DISTRO` (default `agentcore-latest`) names the image used for container sessions, and you can pass a specific image name per session in the TUI.

For Windows setups where sessions must be visible to services rather than only to one interactive login, set `SXMUX_RUNTIME_DIR` to a machine-wide registry directory (for example `C:\ProgramData\sxmux`) and `SCORPIOX_MULTIPLEXER_BIN` to the absolute path of the multiplexer executable.

---

## Running arbitrary commands: `--cmd`

A session does not have to run an agent. With `--new` plus `--cmd`, any session becomes a managed one-shot command runner:

```
scorpiox-tmux --new buildbox --cmd "make -j8" --wait --timeout 3600
scorpiox-tmux --new job1 --cmd "npm test" --env NODE_ENV=ci --on-exit kill --output-json
```

Useful companions:

- `--env KEY=VALUE` (repeatable) — environment variables for the command.
- `--on-exit keep|kill|banner` — what happens to the session when the command finishes: stay open, be killed, or show a banner.
- `--wait` — block until the command finishes (good for pipelines).
- `--timeout <seconds>` — maximum session runtime.
- `--harness NAME` — tag the session with a harness name, for example `--harness codex`.

---

## Configuration

All `TMUX_*` keys live in the same `scorpiox-env.txt` files described in the [configuration and profiles guide](scorpiox-env.md), so the usual cascade applies: global install file, then your user file, then the project file, then profiles, then environment variables. Run `scorpiox-config --json` to see the effective values.

The keys you are most likely to touch:

| Key | Meaning |
|-----|---------|
| `TMUX_REMOTE_HOST` | Remote host for `TMUX_MODE=remote` sessions |
| `TMUX_REMOTE_BASE` | Project search path(s); colon-separated on Unix, semicolon on Windows |
| `TMUX_MODE` | `local` or `remote` |
| `TMUX_LAUNCH_MODE` | `unshare`, `podman`, `wsl`, or `native` |
| `TMUX_BACKEND` | `tmux` (legacy CLI) or `sxmux` (native); auto-detected on Unix, always `sxmux` on Windows |
| `TMUX_DEFAULT_DISTRO` | Default container image for new sessions |
| `TMUX_WORKTREE_BASE` | Where per-session git worktrees are created |
| `TMUX_PODMAN_IMAGE` | Image used for `podman` sessions |
| `TMUX_BIND_HOST_BINS` / `TMUX_BIND_USER_CONFIG` | Whether container sessions reuse host binaries and your user config (both on by default) |
| `SXMUX_RUNTIME_DIR` | Session registry directory; set it machine-wide on Windows |

---

## Quick reference

| Task | CLI | TUI |
|------|-----|-----|
| Launch the panel | `scorpiox-tmux` | — |
| List sessions | `--list` | `/list` |
| New session | `--new <project> [--name S] [-m MODEL]` | `/new <project>[:session]` |
| Start or resume | `--enter <project>` | `/enter <project>` |
| Attach | `--resume <session>` | `/resume <session>` |
| Restart | `--restart <session>` | `/restart <session>` |
| Kill | `--kill <session>` | `/kill <session>` |
| Snapshot pane | `--peek <session>` | `/peek <session>` |
| Full pane + scrollback | `--watch <session>` | `/watch <session>` |
| Send input | `--send <session> <message>` | `/send <session> <command>` |
| List projects | `--projects` | `/projects` |
| Quit | `--help` for usage | `/quit` |