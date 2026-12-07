# Isolated Git Worktrees for Parallel Agent Sessions

When you start a **named** SCORPIOX CODE session on a git repository, the session manager (`scorpiox-tmux`) automatically gives it its own **git worktree**: a separate checkout of the repository on its own branch. Two agents working on the same repository at the same time never share a working tree, never overwrite each other's files, and never collide over the same session store.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** name your session and SCORPIOX CODE builds the isolation for you — one session, one branch, one checkout.

---

## When a worktree is created

A worktree is created only when **all three** of these are true:

1. You give the session a name that differs from the project — `scorpiox-tmux --new myproject --name fix-bug`, or `/new myproject:fix-bug` in the TUI.
2. The project directory is a real git repository.
3. git is available on the machine (or, for a remote session, on the remote host).

If any of them is not true, the session simply runs in place:

| Situation | What happens |
|-----------|--------------|
| No `--name` (session name = project name) | Runs in the project checkout itself — there is only one session, so there is nothing to collide with. |
| The project is a plain folder (not a git repo) | Runs in that folder. This has always been the intent. |
| git is not installed | Runs in the project directory; worktrees are an optimisation, not a requirement. |
| The project **is** a git repo but the worktree cannot be created | SCORPIOX CODE **aborts with an error** instead of quietly falling back to the main checkout — see "Fail loudly" below. |

## Worktree layout

Worktrees are placed in a `.worktrees` folder next to the repository, beside your other checkouts on the same volume:

```
/codebases/myproject                     the main checkout
/codebases/.worktrees/myproject-fix-bug  worktree for session "fix-bug"
/codebases/.worktrees/myproject-review   worktree for session "review"
```

Each worktree gets a fresh branch named after the session (`fix-bug`, `review`). If a branch with that name already exists and is not checked out elsewhere, it is reused in the new worktree; if a worktree for that session name already exists and is populated, it is reused as-is. Session names follow tmux's rules: a dot in the name is stored as an underscore, so `v1.2` becomes `v1_2` in both the branch name and the folder name.

To put worktrees somewhere else entirely, set the `TMUX_WORKTREE_BASE` configuration key (for example `TMUX_WORKTREE_BASE=/codebases/.worktrees` on Unix, or a path on another drive on Windows). This key is part of the usual configuration cascade, so you can set it in `scorpiox-env.txt` or as an environment variable — see [Configuration and Profiles](scorpiox-env.md). When it is unset, SCORPIOX CODE derives the location from the same project search paths it uses to find your repositories, so worktrees always land on the same volume as the repos.

For sessions that run on a remote host, the worktree is created on that host, in the same relative layout beside the repository.

## Fail loudly: no silent fallback to main

Earlier versions could quietly drop a named session onto the main checkout when worktree creation failed. That caused a real collision: two named sessions landed on one working tree, shared one session store, and answers to one name started coming from the other agent.

Today, if the project is a git repository and its worktree cannot be created (for example the branch already exists elsewhere, or the repository is locked), `scorpiox-tmux` **refuses to start** and tells you why:

```
Worktree failed for 'fix-bug' on 'myproject': git worktree add failed ...
  Refusing to start on the main checkout - it would collide with
  any other session on this repo (shared working tree and shared
  .scorpiox/sessions).
  Fix git worktree, or pass --allow-main to run on main anyway.
```

If you genuinely want a session on the main checkout — for example a single read-only agent — pass `--allow-main` explicitly:

```
scorpiox-tmux --new myproject --name quick-look --allow-main
```

## The three kinds of session

Every named session records where it actually lives, so `--list`, the TUI, and the bot API can always find it. There are three kinds:

| Kind | Created by | Where the session runs |
|------|-----------|------------------------|
| Worktree | `--new <project> --name <name>` on a git repo | Its own checkout at `<base>/.worktrees/<project>-<name>` on branch `<name>` |
| Direct folder | `--new /some/dir` (a path on disk) | The folder, used exactly as-is; no worktree, and `--kill` never deletes it |
| Main checkout | No name given, a non-git project, or `--allow-main` | The project checkout itself |

Because every session records its location, killing a session (`--kill <name>`) only releases the mapping — it never deletes your worktrees, repositories, or files.

## Finding sessions again

Because sessions are named and their directories are recorded, you can always come back to one:

- `scorpiox-tmux --list` shows every session and the directory it lives in (worktree sessions are labelled).
- `scorpiox-tmux --resume <name>` (or `/resume <name>` in the TUI) attaches to a running session.
- The agent's own `/resume` inside a session lists chat history from **both** the session's own worktree and the main checkout. Session history is written to both stores, so it survives even if a worktree is later removed, and a session started in a worktree can pick up where a main-checkout session left off.

## Cleaning up

When a session is finished, remove its worktree with the usual git command from the main checkout:

```
git worktree remove .worktrees/myproject-fix-bug
git worktree prune
```

SCORPIOX CODE never does this for you — deleting a worktree is your call. Until you do, the branch (`fix-bug`) stays in the repository, and starting a new session with the same name will reuse the existing worktree and branch.

## Related pages

- [Managing Agent Sessions with scorpiox-tmux](scorpiox-tmux.md) — starting, attaching to, watching, and stopping sessions.
- [Configuration and Profiles](scorpiox-env.md) — where `TMUX_WORKTREE_BASE`, `TMUX_REMOTE_BASE`, and other keys are set.