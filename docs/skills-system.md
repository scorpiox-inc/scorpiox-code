# Skills in SCORPIOX CODE: On-Demand Architecture vs Other Harnesses

You have procedures your agent keeps getting wrong: a release checklist, a house style for migrations, the one flag combination that makes your deploy script work. The natural fix is to write the procedure down once and hand it to the agent. Every agent harness has some version of that idea — prompt libraries, custom slash commands, plugin packs — and most of them push the whole text into every prompt, forever, whether it is relevant or not. That works until you have a dozen procedures, at which point your context window is a phone book and your prompt cache breaks every time you edit a file.

SCORPIOX CODE treats skills as **on-demand loadable instructions**: a skill is a Markdown file that starts as a name and a one-line description, and whose full text enters the context only when someone invokes it. The catalog of names lives in the tool description; the content is fetched on demand; and the catalog is built to be byte-stable so it never invalidates your provider's prompt cache.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** a skill is a `SKILL.md` file with a name and a description; SCORPIOX CODE lists only the names up front, and the agent pulls the full instructions in with `InvokeSkill` exactly when it needs them — or, with lazy loading enabled, discovers them with `SearchSkills` and pays nothing for the catalog at all.

---

## What a skill is

A skill is a folder containing a single `SKILL.md` file:

```
.claude/skills/
└── git-release/
    ├── SKILL.md
    ├── scripts/
    │   └── changelog.sh
    └── references/
        └── release-policy.md
```

`SKILL.md` has two parts. A small YAML header declares the name and when to use it:

```markdown
---
name: git-release
description: Prepare release notes, version bumps, and tagged releases.
argument-hint: [version-bump]
---
```

The Markdown body below the header is the actual instruction set the agent follows: numbered rules, exact commands, templates. When you invoke a skill by hand with `/git-release patch`, any `$ARGUMENTS` placeholder in the body is replaced with what you typed.

Three properties make skills different from just putting text in `CLAUDE.md`:

- **They are out of the context until needed.** Only the name and description occupy the prompt. The body arrives when invoked.
- **They are composable.** An agent can invoke several skills in one turn and follow them in sequence.
- **They are editable in place.** A skill is a plain file; ask the agent to improve it (the built-in `edit-skill` skill knows the exact procedure) and it edits itself.

---

## Where skills load from

SCORPIOX CODE scans a fixed set of locations at startup and whenever the folders change. Each location is a directory of `<name>/SKILL.md` folders:

| Location | Scope | Notes |
|----------|-------|-------|
| `./.claude/skills/` | Project | Highest priority. Committable to version control, shared with the whole team. |
| `./.agents/skills/` | Project | Used only when `.claude/skills/` does not exist in that base directory — the same fallback works at user level. |
| `~/.claude/skills/` | User | Your personal skills on this machine. |
| `~/.agents/skills/` | User | Same fallback at user level. |
| Built-ins (compiled in) | All | Shipped inside the binary, always available, lowest priority. |
| Additional directories | Configured | `ADDITIONAL_SKILLS` in `scorpiox-env.txt` accepts comma-separated local paths, so teams can share one central skills repo. |

When two skills share a name, **project beats user, and user beats built-in**. That is the whole precedence model — no scores, no registration databases. A project can override a user skill (or a built-in) simply by placing a same-named folder next to it.

Built-in skills deserve a special note: because they are embedded in the executable at build time, they exist even on a machine with no config files at all. `scorpiox-builtin-skills list`, `show <skill>`, and `search <query>` let you inspect them from a shell, and `--dump <folder>` can extract them to disk if you want to start editing a copy. Any built-in can be switched off per install with a single config key — `SKILL_CREATE_SKILL=0`, `SKILL_GOOGLEMAPS=0`, and so on — using the same `scorpiox-env.txt` cascade described in [Configuration and Profiles](scorpiox-env.md).

---

## How the agent gets them: InvokeSkill, SearchSkills, and `/skills`

Skills are not a passive documentation folder. The agent has first-class tools for them:

- **`InvokeSkill`** loads a skill by name and returns its content as instructions to follow. Its tool description carries the list of available skills — names, descriptions, and where each file lives — so the model knows what exists without any extra call.
- **`SearchSkills`** is grep-powered search inside skill content, names, and descriptions (`-E` for regex, `-w` for whole words). It exists for the lazy-loading mode below and is auto-enabled whenever the listed catalog is partial.
- **`/skills`** (slash command) shows you what is loaded, where each skill came from, and which session state applies. `/skills-update` git-pulls your additional skills repos in place. `/disable_skill` and `/enable_skill` block and unblock a skill for the current session without deleting anything.

The catalog the model sees is **deterministically ordered** — entries are sorted so that every scan produces byte-identical output. This is not cosmetic: the catalog is part of the tool definitions sent to the provider, and an unstable order would rewrite the prompt and invalidate the provider's prompt cache on every reload. SCORPIOX CODE also skips rescanning entirely when none of the skill folders have changed.

### Lazy loading: pay for the catalog only when it pays off

With a small number of skills, listing every name and description up front is fine. With hundreds, even the names cost tokens. SCORPIOX CODE's answer is a filter pipeline, configured in `scorpiox-env.txt`:

| Key | What it does |
|-----|--------------|
| `TOOL_SEARCHSKILLS=1` | Lazy mode: skills are not listed in `InvokeSkill`; the agent must discover them with `SearchSkills` first. |
| `SKILL_LIST_INCLUDE` / `SKILL_LIST_EXCLUDE` | Glob patterns (also readable from pattern files) selecting which skills stay listed. |
| `SKILL_LIST_TOP_PERCENT=N` | Keep only the most-used N% of skills by recorded usage across sessions. |
| `SKILL_LIST_STYLE=names` | List names only, without descriptions — saves tokens. |

Filtering changes what is *listed*, never what is *available*: every skill remains invokable by name and searchable regardless. When the listing becomes partial, search is switched on automatically, so the agent never loses the thread.

### Required skills: the mirror image

If some procedures should never be optional, mark them **required**. Names listed in a `required_skills.txt` file are guaranteed to be active every session:

```
.claude/required_skills.txt                  (user level)
.claude/required_skills.txt                  (project level)
.scorpiox/required_skills.txt                (project level, alternate)
.scorpiox/sessions/<id>/required_skills.txt  (session level, written by the agent)
```

All levels are unioned. With the default settings, the full text of each required skill is injected into the system prompt at session start, and the session tracks which skills were used so continuity survives a restart. You can also force a specific set in with `SYSTEM_PROMPT_SKILLS` (a comma-separated list), which is handy for pipeline agents that must start with a fixed procedure.

---

## Writing and editing skills

You do not need to memorize any of this — the product ships the skills that teach it:

- **`/create-skill <name>`** (built-in `create-skill`) walks the agent through creating a new skill: kebab-case name, frontmatter fields, project-level by default, one skill per job.
- **`/edit-skill <name>`** (built-in `edit-skill`) edits an existing one in place, always reading the full file first and preserving the frontmatter.

Two habits make good skills. First, put the *trigger* in the description — it is the only line the model sees before deciding to invoke. Second, keep supporting scripts and templates next to `SKILL.md` in the same folder; the agent is told where the file lives, so it can use the folder as a private base directory.

---

## How other harnesses do skills

Every major harness has converged on the same file format — a Markdown file with YAML frontmatter, usually named `SKILL.md` — but they differ in what happens around it. Here is the honest comparison:

| Harness | Format | How content reaches the model | Catalog cost | Extensibility model |
|---------|--------|-------------------------------|--------------|---------------------|
| **SCORPIOX CODE** | `SKILL.md` (compatible with the Claude ecosystem) | On demand via `InvokeSkill`; optional full injection for required skills | Names + descriptions in the tool description; can go fully lazy with `SearchSkills` | Plain folders in a documented cascade (project > user > built-in), plus shared `ADDITIONAL_SKILLS` repos |
| **Claude Code** | `SKILL.md` | Frontmatter of each skill is preloaded into the system context; body loads when invoked | One description per skill, always present | Plugin bundles that can carry skills, commands, agents, hooks, and MCP servers together |
| **OpenCode** | `SKILL.md` (or plain Markdown at source root) | Advertised when relevant, loaded with a skill tool | Per-skill description, always present | Config-array sources, including remote HTTP catalogs |
| **Codex CLI** | Custom prompts as TOML files | Invoked as explicit prompt commands | Prompt names | Prompt-command files; no skill cascade or session tracking |
| **Pi** | Markdown instruction files / system-prompt extensions | Loaded into the prompt at start | Full text in context | Minimal extension surface; instructions are files you wire in yourself |
| **Hermes** | Instruction snippets attached to profiles | Injected into the prompt | Full text in context | Profile-bound templates |

The pattern: most harnesses solve *storage* (where skill files live) and treat *delivery* as an afterthought — everything relevant gets pasted into the context at session start, and the prompt cache is whatever it is. A few details where SCORPIOX CODE deliberately differs:

- **Cache-stable delivery.** The skill catalog is part of the tool definitions sent with every request. SCORPIOX CODE sorts it deterministically, skips rescans when nothing changed, and caches the built description against a signature of the config and folder timestamps. The result: editing a skill file mid-session does not silently blow away a large provider prompt cache.
- **A cost dial, not a philosophy.** Lazy loading, include/exclude globs, usage-based top-percent listing, and names-only mode are all config keys in one file — you can run with everything listed on a small project and everything lazy on a large one.
- **Session-aware required skills.** The agent writes which skills were needed into session state, survives restarts, and is nudged to invoke anything that went missing — a feedback loop most harnesses simply do not have.
- **Built-ins that cannot go missing.** A shipped-in-binary skill layer means the create/edit/search procedures work on a fresh install with no config, while still being overridable and disableable.

---

## Related pages

- [Native MCP 2.0 & OAuth 2.1](mcp.md) — skills teach the agent *when and how* to use tools; MCP delivers the tools themselves. A built-in skill even teaches the agent to prefer the native MCP commands.
- [Configuration and Profiles](scorpiox-env.md) — every skill setting on this page is a `KEY=VALUE` line in `scorpiox-env.txt`.
- [Bot VNC](bot-vnc.md) — an example of a built-in skill carrying an entire agent-side contract (the preferred-vnc desktop flow).
