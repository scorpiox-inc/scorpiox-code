# Lazy Skill Loading: Let the Agent Find Skills It Needs

A skill catalog has a price. When SCORPIOX CODE lists every skill name and description up front, that catalog rides along in the tool definitions on every single request — even when the task has nothing to do with any of your skills. With a handful of skills that is a rounding error. With hundreds, it is thousands of tokens per turn, and every catalog edit reshapes the prompt and breaks your provider's prompt cache.

Lazy skill loading flips the model around: the skills are **not listed at all**. The agent carries a single tool, `SearchSkills`, and discovers procedures by keyword exactly when it suspects one exists. This page explains what changes in the prompt, what it costs you, and how to enable the mode.

Docs for SCORPIOX CODE @ `656a040`.

For the overall architecture — what a skill is, where skills load from, and how `InvokeSkill` works — see [Skills in SCORPIOX CODE](skills-system.md). This page zooms in on one setting: whether the catalog is listed up front or searched on demand.

---

## The two modes

### Listed mode (default)

By default, the description of the `InvokeSkill` tool carries the full catalog: a line per skill with its name and one-line description, deterministically sorted so the text is byte-stable across reloads and prompt caches survive catalog edits. The model sees the whole menu before the first turn, so it can jump straight to the right skill — zero discovery cost.

### Lazy mode: `TOOL_SEARCHSKILLS=1`

Setting `TOOL_SEARCHSKILLS=1` in `scorpiox-env.txt` removes the catalog from the prompt. The `InvokeSkill` description becomes a short pointer: invoke a skill by name, and use the `SearchSkills` tool first to discover available skills by keyword. The model now pays a **discovery step** — one extra tool call that greps skill content, names, and descriptions — but the catalog itself never occupies prompt space.

One nuance worth knowing: when lazy mode is on with no listing filters, **built-in skills are still listed**; only project and user skills go unlisted. So the discovery step mostly applies to your own skills.

---

## The trade-off, in tokens

| | Listed mode | Lazy mode (`TOOL_SEARCHSKILLS=1`) |
|---|---|---|
| Prompt contents | One line per skill (name + description) for every request | A two-sentence tool description; no catalog |
| Per-turn token cost | Grows linearly with the number of skills | Constant, no matter how many skills exist |
| Discovery | None — the model sees the menu | One `SearchSkills` call before the first invocation |
| Prompt cache | Stable while the catalog text is stable; a catalog edit changes the tool description | Catalog edits cost nothing in the prompt |
| Best for | Small-to-medium catalogs the agent uses often | Large catalogs (hundreds of skills), long sessions, strict token budgets |

The break-even intuition: if the listed catalog costs more tokens per request than one search per session, lazy wins — and for a catalog of a few hundred skills in a long session, that math almost always favors lazy mode. If your agent uses most of your skills every session, listing saves round-trips instead.

Filtering can also happen in between. `SKILL_LIST_INCLUDE` / `SKILL_LIST_EXCLUDE` (with optional `SKILL_LIST_INCLUDE_FILE` / `SKILL_LIST_EXCLUDE_FILE` pattern files), `SKILL_LIST_TOP_PERCENT=N`, and `SKILL_LIST_STYLE=names` shrink or reshape the listed set — and whenever the listing becomes **partial**, `SearchSkills` is switched on automatically, in memory only, so hidden skills stay discoverable. Filtering changes what is listed, never what is available: every skill remains invokable by name. See [Skills in SCORPIOX CODE](skills-system.md) for the full filter table.

---

## The `SearchSkills` tool

`SearchSkills` is grep-powered. It searches **inside** skill file content, names, and descriptions using the bundled grep engine, and returns matching skill names and descriptions.

Parameters:

| Parameter | Required | Meaning |
|---|---|---|
| `pattern` | yes | Grep search pattern matched against skill content, names, and descriptions. Fixed strings by default; regex with `-E`. **An empty pattern lists all available skills.** |
| `flags` | no | Optional grep flags: `-i` (case-insensitive, the default), `-E` (regex), `-w` (whole word). Example: `-E -i`. |

Only those three flags are accepted — anything else in the flags string is ignored.

Typical uses:

- **Discover before invoking.** The core lazy-mode workflow: search for a keyword like `deploy` or `release`, pick the matching skill, then load it with `InvokeSkill`.
- **Browse the whole catalog.** Call `SearchSkills` with an empty pattern (`pattern: ""`) to get every available skill listed in one result — useful in interactive sessions when you want the menu on demand rather than in every prompt.
- **Search by content, not just name.** Because the search covers file content, you can find a skill by a phrase that appears inside its instructions even when you do not know its name.

---

## Enabling it

The setting is one key in `scorpiox-env.txt`:

```
TOOL_SEARCHSKILLS=1
```

The shipped environment file sets `TOOL_SEARCHSKILLS=0` with the comment "Disabled by default — enable via TOOL_SEARCHSKILLS=1", and the built-in defaults bundled with the binary agree: **`0` (lazy mode off)** in both the built-in registry and the embedded defaults. One caveat for transparency: the interactive config editor's registry lists this key with a built-in default of `1`. If you manage configuration through that registry rather than the environment file, verify the effective value in your install — the two defaults disagree at this commit, and the environment file's `0` is the one the shipped file relies on.

Whatever wins the cascade for other keys works the same way here — see [Configuration and Profiles](scorpiox-env.md) for the full cascade and per-profile overrides.

After the change, restart the session. The `SearchSkills` tool appears in the agent's tool list, the `InvokeSkill` description loses the catalog, and discovery happens on demand.

---

## Related pages

- [Skills in SCORPIOX CODE](skills-system.md) — skill anatomy, load locations, the full filter pipeline, required skills.
- [Configuration and Profiles](scorpiox-env.md) — the configuration cascade and profile system, including how this key can be overridden per profile.