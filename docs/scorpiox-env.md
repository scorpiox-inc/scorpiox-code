# Configuration and Profiles

SCORPIOX CODE reads all of its settings — provider, model, tools, logging, permissions — from a single file name: `scorpiox-env.txt`. It is a plain text file of `KEY=VALUE` lines that you can open in any editor. There is no database, no registry, and no JSON blob to hand-maintain.

This page explains the configuration cascade (which file wins when several exist), how environment files work, and how named profiles let you keep several complete settings sets around and switch between them with `/profile` (saved switch) or `/use` (session-only switch).

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** every setting is a `KEY=VALUE` line in a `scorpiox-env.txt` file, files stack from most general to most specific, and a named profile is just one more file stacked on top.

---

## The configuration cascade

At startup, SCORPIOX CODE loads settings in five layers. Each layer overrides the one before it, so the most specific setting always wins:

| # | Layer | Location | Typical use |
|---|-------|----------|-------------|
| 1 | Built-in defaults | (compiled in) | Sensible out-of-the-box values |
| 2 | Global | `scorpiox-env.txt` next to the SCORPIOX CODE executable | Machine-wide defaults for everyone using the install |
| 3 | User | `~/.claude/scorpiox-env.txt` | Your personal settings on this machine |
| 4 | Project | `.claude/scorpiox-env.txt` or `.scorpiox/scorpiox-env.txt` in the current project directory | Per-repository overrides, committable to version control |
| 5 | Active profile | `scorpiox-env/<name>.txt` under any of the layers above | A named settings overlay you switch between (see below) |

On top of the files, operating system environment variables override everything. That makes CI pipelines and throwaway shells easy: set a variable, run SCORPIOX CODE, and no file needs to change.

A few practical consequences:

- A project file beats your user file, which beats the global install file. You can commit project defaults for the team without touching your personal configuration.
- Both `.claude/` and `.scorpiox/` work for the project layer; pick one per project and stick with it.
- Keys you never set anywhere fall through to the built-in defaults, so a minimal `scorpiox-env.txt` with two or three lines is a perfectly valid configuration.

---

## Writing an environment file

A `scorpiox-env.txt` file is one setting per line:

```
# scorpiox-env.txt — user level: ~/.claude/scorpiox-env.txt
PROVIDER=anthropic
MODEL=claude-sonnet-4-5
TOOLS=on
LOG_LEVEL=info
```

Comments start with `#`. Values are plain strings and booleans (`on`/`off`, `true`/`false`). Keys are case-sensitive and written in the same style throughout: provider and authentication keys, model and streaming keys, tool switches, logging, permissions, and so on.

You have three ways to edit configuration:

1. **Edit the file directly** — any text editor works, changes are picked up on reload.
2. **`/config` in chat** — opens the built-in configuration editor, grouped into sections (Provider & Authentication, Model & Streaming, Tools, Logging, Permissions, and more) with text fields and choice pickers. The editor writes back to the appropriate layer for you.
3. **Environment variables** — for one-off runs, set the same key names as real environment variables.

Never commit secrets such as API keys or JWT secrets to a project-level environment file; keep those in your user-level file or in environment variables.

---

## Profiles: several settings sets, one install

A profile is just another `scorpiox-env.txt`-style file, named and stacked on top of the cascade. Profiles live in a `scorpiox-env/` folder beside the environment files:

```
~/.claude/
  scorpiox-env.txt        <- your user settings
  scorpiox-env/
    work.txt              <- profile "work"
    personal.txt          <- profile "personal"
    bigctx.txt            <- profile "bigctx"
```

A profile contains only the keys that differ from your base configuration — the delta, not a full copy. When `ACTIVE_PROFILE` names a profile, that file is loaded as the top file layer, overriding whatever the earlier layers said. Values it does not mention are inherited from your normal cascade, exactly as if you had deleted those lines.

This is the fast way to answer questions like:

- "Which model and provider should this repo use?" — a project-level profile per repo.
- "What if I want a much larger context window for this one task?" — a `bigctx.txt` profile you activate for an hour, then turn off.
- "Work vs. personal accounts" — one profile each, no file juggling.

A profile can also set `STARTUP_DIR`, so activating it moves you into the matching project directory before the session starts.

---

## `/profile` vs `/use`: the one distinction that matters

Both commands switch profiles. The difference is whether the choice is **saved**.

| | `/profile <name>` | `/use <name>` |
|---|---|---|
| What it does | Saves the switch | Switches for this session only |
| Written to disk? | Yes — records the active profile in your user-level file | No — nothing is written |
| After restart | Stays active | Gone; you return to your saved profile |
| Turn it off with | `/profile off` | `/use off` |

**Use `/profile`** when the choice should persist: your daily working profile, the provider for a machine, a long-running project setup. The switch is applied live — SCORPIOX CODE reloads its configuration and provider immediately, and reverts automatically if the new profile fails to load.

**Use `/use`** when the choice is temporary: a single task that needs a different model, a quick experiment, a one-off session on someone else's machine or shell. Because nothing is written to disk, your saved configuration is untouched and your next session starts exactly as it always did. If you send `/use` while a response is still generating, the switch is safely queued and applied before the next step.

Both commands share the same conveniences:

- Run them with no argument to list your available profiles and see which one is active (`/use` also shows any queued session-only switch).
- Tab completion offers `off` first, then every profile name.
- `/profile` with no picker available simply lists profiles in chat.
- If a profile name is not found, both commands say so and point you at the list.

---

## Quick recipes

**Set a machine-wide default model.** Add `MODEL=...` to `~/.claude/scorpiox-env.txt`.

**Give a repo its own settings.** Create `.claude/scorpiox-env.txt` in the project root and commit it. Team members' user-level files still override it, and environment variables still override everything.

**Try a profile without committing to it.** Create `~/.claude/scorpiox-env/bigctx.txt` with the extra keys, then `/use bigctx` for the session. If you like it, `/profile bigctx` to make it stick.

**Go back to plain settings.** `/profile off` clears the saved profile; environment variables you set in the shell still win while they are set.

---

*Docs for SCORPIOX CODE @ `656a040`.*