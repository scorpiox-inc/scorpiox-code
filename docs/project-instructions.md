# Project Instructions in SCORPIOX CODE: CLAUDE.md and AGENTS.md

The fastest way to make SCORPIOX CODE behave the way your team works is to put your instructions in a plain markdown file at the root of your repository. SCORPIOX CODE reads that file at startup and folds it into the system prompt, so every response — code, explanations, commits — follows your rules without you repeating yourself in chat.

Docs for SCORPIOX CODE @ `6c57b09`.

> **The whole idea in one line:** drop a `CLAUDE.md` (or `AGENTS.md`) in the project root, and SCORPIOX CODE loads it once, injects it as a stable system-reminder block, and caches it — so your instructions apply to every turn while keeping prompt-cache hit rates above 99%.

Source of truth: `sx_systemprompt.c` and `sx_systemprompt.h` at commit `6c57b09`.

---

## Which file SCORPIOX CODE looks for

SCORPIOX CODE checks the current working directory — the project root you launched the CLI from — for a single instructions file:

1. **`CLAUDE.md` first.** If it exists, it is used. Full stop.
2. **`AGENTS.md` as a fallback.** This happens only when `CLAUDE.md` is absent. `AGENTS.md` is the open, cross-tool standard for coding-agent instructions, and SCORPIOX CODE supports it so the same repo works across tools.
3. **Neither file?** Nothing is injected, and that is a perfectly fine setup. The base system prompt works on its own.

The two files are **never merged**. If both exist, `CLAUDE.md` wins and `AGENTS.md` is ignored. If you want to migrate a repository from one name to the other, rename the file; do not expect the contents to combine.

```text
my-project/
  CLAUDE.md        <- used, if present
  AGENTS.md        <- ignored while CLAUDE.md exists
  src/
  ...
```

## What SCORPIOX CODE does with the file

At startup, SCORPIOX CODE reads the file and wraps its contents in a `<system-reminder>` block that is inserted into the system prompt:

```text
<system-reminder>
As you answer the user's questions, you can use the following context:
# claudeMd
Codebase and user instructions are shown below. Be sure to adhere to these
instructions. IMPORTANT: These instructions OVERRIDE any default behavior and
you MUST follow them exactly as written.

Contents of /path/to/CLAUDE.md (project instructions, checked into the
codebase):

[contents of your file]

      IMPORTANT: this context may or may not be relevant to your tasks.
      You should not respond to this context unless it is highly relevant
      to your task.
</system-reminder>
```

Two details matter here:

- **The instructions override default behavior.** The block tells the model explicitly that your project instructions take precedence over its built-in defaults, so conventions like "always use pnpm" or "never edit generated files" are followed, not merely suggested.
- **The block is delivered as a system-reminder, not as a user message.** It sits in the system context alongside the base prompt, which keeps your instructions authoritative for the whole session and invisible in the visible chat history.

There is a size ceiling: the instructions file is read in full only if it fits within a 64 KB prompt budget. A file that large would already be doing too much — see the writing tips below.

## Prompt caching: why the file is read once

Prompt caching is one of the biggest levers on both cost and latency. Providers cache the front of a prompt and bill cached tokens at a steep discount, but a cache hit requires the cached prefix to be **byte-identical** between requests.

SCORPIOX CODE protects that stability deliberately:

- The instructions block is **generated once per session** and held in memory. Every subsequent turn replays the exact same bytes, so the cached prefix stays valid and hit rates stay above 99%.
- **Mid-session changes to the file do not reshuffle the prompt.** If you edit `CLAUDE.md` while a session is running, the edit takes effect on the next session (or after a cache reset), not by rewriting the front of the prompt mid-conversation — which would have thrown away the cache and made you pay full price for the entire context again.
- Nothing that changes per turn (timestamps, tool state churn) is smuggled into the instructions block.

The practical rule: **keep `CLAUDE.md` stable during a working session.** Batch your edits, apply them, then start a fresh session.

## How this compares to other coding agent harnesses

Project instruction files have become an industry convention, but the mechanics differ. Here is how the major harnesses handle it:

| Harness | Instruction file | How it enters the prompt | Cache behavior |
|---------|------------------|--------------------------|----------------|
| **SCORPIOX CODE** | `CLAUDE.md`, falling back to `AGENTS.md` (never merged) | Read once at startup, injected as a static `<system-reminder>` block, cached in memory for the session | Prefix stays byte-stable; 99%+ cache hits |
| **Anthropic Claude Code** | `CLAUDE.md` (plus memory imports) | Loaded at launch and layered into system context with `@imports` resolved | Stable prefix; caching-friendly |
| **OpenAI Codex CLI** | `AGENTS.md` | Open cross-tool standard; discovered from the repo and injected as developer context | Stable within a session |
| **Cursor** | `.cursorrules` (legacy), now `.cursor/rules/*.mdc` | Rule files with glob-scoped attachment; matched rules are injected per request | Per-rule scoping can restructure the prompt between turns, which lowers cache hit rates |
| **Aider** | `.aider.conf.yml` settings, `CONVENTIONS.md` referenced in chat | Conventions are appended as a system-prompt extra; often re-read and re-appended per interaction | Re-appended context can vary the prompt and reduce caching |

The pattern that stands out: harnesses that **scope and re-inject rules per turn** (Cursor's glob-matched rules, chat-append conventions) constantly mutate the prompt, forcing full-price re-processing of the context. SCORPIOX CODE takes the opposite trade: one file, read once, injected as a frozen block. You give up per-glob rule scoping in exchange for a prompt prefix that barely moves — which is why a long SCORPIOX CODE session mostly bills at the cached rate.

A few practical consequences of the SCORPIOX CODE design:

- **One file, one behavior.** There is no rule-matching engine to reason about; the file you write is exactly what the model receives.
- **No surprises mid-session.** Cursor-style dynamic scoping can change model behavior between turns as files are touched; SCORPIOX CODE's session-stable block does not.
- **Cross-tool repos work.** Keeping `AGENTS.md` means Codex-based tools read the same instructions SCORPIOX CODE reads, with no duplication.

## Writing a good instructions file

The file goes into the system prompt on every request, so treat it like production configuration:

```markdown
# Project: acme-api

## Stack
- Node.js 22, TypeScript strict mode, pnpm (never npm or yarn).

## Commands
- Test: `pnpm test`
- Lint: `pnpm lint --fix`

## Conventions
- All database access goes through `src/db/`; never write SQL in route handlers.
- Add a changeset for any user-visible change.
- Do not edit files under `src/generated/`.
```

- **Be imperative and specific.** "Use pnpm, not npm" beats "consider package managers."
- **Include the commands** the model needs (test, build, lint) so it stops guessing.
- **State the don'ts.** Protected directories, generated code, and forbidden patterns belong here.
- **Keep it under a few KB.** Everything in the file rides along on every request; a bloated file costs tokens on every turn.
- **One file per repo.** Nested per-directory instruction files are not part of this design; put everything in the root file.

## Turning project instructions off

If you need to run SCORPIOX CODE without project instructions — for debugging the base prompt, or in an environment where the repo file should not apply — set the `PROMPT_INCLUDE_CLAUDEMD` setting to `0` in any layer of your configuration, or as an environment variable:

```text
PROMPT_INCLUDE_CLAUDEMD=0
```

When disabled, no instructions block is injected at all. The setting defaults to `1` (enabled). See the [Configuration and Profiles](scorpiox-env.md) page for how settings layers stack and how environment variables override files.

## Related pages

- [Configuration and Profiles](scorpiox-env.md) — the `scorpiox-env.txt` cascade where `PROMPT_INCLUDE_CLAUDEMD` lives.
- [Usage Observability](usage-observability.md) — watch cache read/write tokens in the status bar and see the caching benefit of a stable prompt.
- [Keepalive](keepalive.md) — keep the prompt cache warm between turns so cached hits persist.
- [Conversation Compaction](conversation-compaction.md) — what happens to context when a session grows long.