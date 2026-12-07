# Reasoning Effort Control

Reasoning models think before they answer — and how much they think is a knob you control. This page covers everything about setting **reasoning effort** in SCORPIOX CODE: the in-session `/reasoning_effort` command, the per-provider configuration keys, where slash-command changes land in the configuration cascade, and how SCORPIOX CODE's approach compares to other harnesses.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** reasoning effort is one `KEY=VALUE` setting per provider, all of them start empty (nothing extra sent), and the `/reasoning_effort` command changes the OpenAI-style key live for your current session.

---

## What reasoning effort does

Reasoning-effort models (OpenAI o-series and GPT-5 family, Codex subscription models, and reasoning models reachable through GitHub Copilot) spend extra internal computation before producing an answer. The effort level trades depth against speed and cost:

| Level | Behavior |
|-------|----------|
| `low` | Minimal thinking — fastest responses, best for simple edits and lookups |
| `medium` | Balanced default for mixed workloads |
| `high` | Deep thinking — best for complex debugging, architecture, hard algorithms |
| `max` | Maximum thinking budget (supported on OpenAI-style and Codex settings; see provider notes below) |
| `off` | Do not send an effort setting at all, so the backend uses its own default |

Higher effort generally means better results on hard problems, at the cost of more latency and more thinking tokens.

---

## The `/reasoning_effort` command

Inside a session, set the effort live with:

```
/reasoning_effort high
```

- `/reasoning_effort low` / `medium` / `high` / `max` — sets the effort level and updates the live environment for the rest of the session.
- `/reasoning_effort off` — clears the setting; no effort value is sent with requests, so the backend uses its own default.
- `/reasoning_effort` on its own — prints the current level and the usage reminder.

The command writes the `OPENAI_REASONING_EFFORT` configuration key. On the Codex and Copilot providers, that key is still honored as a fallback (see below), so the command works across all three reasoning-capable providers.

Changes take effect on your **next request** — the setting applies as soon as the value is set, with no restart required.

---

## Per-provider configuration keys

For permanent configuration, set the key that matches your provider in your `scorpiox-env.txt` file (see [Configuration and Profiles](scorpiox-env.md) for the full cascade).

| Provider | Key | Accepted values | Fallback order |
|----------|-----|-----------------|----------------|
| OpenAI-compatible (`PROVIDER=openai`) | `OPENAI_REASONING_EFFORT` | `low`, `medium`, `high`, `max` | — |
| Codex / ChatGPT (`PROVIDER=codex`) | `CODEX_REASONING_EFFORT` | `low`, `medium`, `high`, `max`, `off` | `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT` |
| GitHub Copilot (`PROVIDER=copilot`) | `COPILOT_REASONING_EFFORT` | `low`, `medium`, `high` | `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT` |
| Any provider (generic) | `REASONING_EFFORT` | `low`, `medium`, `high`, `max` | Read only when the provider-specific key is empty |

Example:

```
# scorpiox-env.txt
PROVIDER=codex
CODEX_REASONING_EFFORT=high
```

### How each provider reads the value

**OpenAI provider** reads `OPENAI_REASONING_EFFORT` and sends it as the `reasoning_effort` field on every Chat Completions request. When the key is empty, the field is not sent at all. This is the key the `/reasoning_effort` command updates, so it also serves as the cross-provider fallback for Codex and Copilot.

**Codex provider** checks, in order: `CODEX_REASONING_EFFORT`, then `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT`. The result is sent as the `reasoning` setting on Codex Responses API requests. `off` (also accepted: `none` or `0`) means no reasoning is requested; if nothing is set anywhere and `THINKING=1` is enabled, effort defaults to `high`.

**Copilot provider** checks, in order: `COPILOT_REASONING_EFFORT`, then `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT`. The result is sent as `reasoning_effort` on the request. `off` (also `none` or `0`) means the field is omitted, leaving the backend's default thinking. As a convenience, `max` on a Gemini model through Copilot is mapped to `high`.

### Values that differ between providers

- **`max`** is meaningful for OpenAI-style and Codex settings. The Copilot key officially accepts `low`, `medium`, `high` only — `max` there gets mapped down to `high` on Gemini models.
- **`off`** on OpenAI-style and Copilot keys means "clear the key so nothing extra is sent." On the Codex key it explicitly requests no reasoning (`off`, `none`, and `0` are equivalent).
- The **generic `REASONING_EFFORT`** key is a convenience: set it once and both Codex and Copilot pick it up when their own key is empty. The OpenAI provider reads only `OPENAI_REASONING_EFFORT`, so set that key (or use the slash command) when you are on the OpenAI provider.

---

## Persistence: what happens after `/reasoning_effort`

The slash command updates the setting **live for the current session** — the in-memory value and the environment for the running process change immediately, and every subsequent request uses the new level.

That change is intentionally session-scoped. If you want the level to survive restarts, make it permanent in your configuration cascade, writing the key to the layer you want:

| Layer | File | Use for |
|-------|------|---------|
| Global | `scorpiox-env.txt` next to the SCORPIOX CODE executable | Machine-wide default for everyone |
| User | `~/.claude/scorpiox-env.txt` | Your personal default everywhere |
| Project | `.claude/scorpiox-env.txt` or `.scorpiox/scorpiox-env.txt` | Per-repository default, committable to version control |

For example, to always run at `high` on your user level:

```
# ~/.claude/scorpiox-env.txt
OPENAI_REASONING_EFFORT=high
```

Operating system environment variables also work for one-off runs: set `OPENAI_REASONING_EFFORT=medium` in the shell before starting SCORPIOX CODE and no file changes.

The full ordering of layers — which file wins when several set the same key — is described in [Configuration and Profiles](scorpiox-env.md).

---

## How other harnesses handle reasoning effort

| Harness | Approach |
|---------|----------|
| **SCORPIOX CODE** | Explicit, per-provider keys in plain text config, plus a live in-session `/reasoning_effort` command with an `off` value that suppresses the setting entirely. You always know what is on the wire. |
| **Official coding CLIs** (for example the Claude Code CLI) | Expose thinking through a separate toggle (`/think`, `THINKING`, or extended-thinking keywords) rather than a numeric effort level. Effort stays implicit in how much the model thinks. |
| **Editor-integrated agents** (Copilot in VS Code, Cursor, and similar) | Hide effort completely — the product decides when and how deeply to reason, and there is no user-facing setting at all. |
| **Raw API clients** | Full control, but you must know each endpoint's parameter name (`reasoning_effort`, `reasoning.effort`, thinking budgets) and manage it in every request yourself. |

SCORPIOX CODE's position: explicit like a raw API client, but with one consistent config style and a live command so you can adjust depth mid-conversation without leaving chat.

---

## Quick reference

```
# In-session
/reasoning_effort high        # set effort for this session
/reasoning_effort             # show current level
/reasoning_effort off         # send nothing, use backend default

# Permanent (scorpiox-env.txt)
OPENAI_REASONING_EFFORT=high    # openai provider (also fallback for codex/copilot)
CODEX_REASONING_EFFORT=high     # codex provider: low|medium|high|max|off
COPILOT_REASONING_EFFORT=high   # copilot provider: low|medium|high
REASONING_EFFORT=high           # generic: applies to codex/copilot when their key is empty
```

Related pages: [Configuration and Profiles](scorpiox-env.md), [Using the OpenAI Provider](openai-provider.md), [Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE](codex-provider.md), [Using GitHub Copilot CLI Subscription in SCORPIOX CODE](copilot-provider.md).