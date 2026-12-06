# Reasoning Effort Control

Reasoning effort decides how much "thinking" a reasoning model does before it answers. Higher effort generally means slower first tokens but stronger results on hard problems; lower effort means faster, cheaper responses. SCORPIOX CODE gives you two ways to control it: a slash command for live changes mid-session, and per-provider configuration keys for permanent setup.

Source of truth: `sx.c`, `scorpiox-env.txt`, and the openai, codex, and copilot provider request paths at commit `6c57b09`.

---

## The slash command: `/reasoning_effort`

```
/reasoning_effort <low|medium|high|max|off>
```

| Form | What it does |
|------|--------------|
| `/reasoning_effort` (no argument) | Shows the current effort level, or `(not set)` if none is configured, followed by the usage line. |
| `/reasoning_effort low` / `medium` / `high` / `max` | Sets the effort level for this session. |
| `/reasoning_effort off` | Clears the setting entirely — no reasoning effort is sent to the model. |

Tab completion suggests all five values.

The change takes effect immediately for requests sent after you make it, and it updates the live environment for the running process, so it works even if the key was never written to any configuration file.

**Persistence:** slash-command changes are session-only. They live in memory (and in the process environment) until SCORPIOX CODE exits. If you want a level to stick across restarts, write the corresponding configuration key into one of your `scorpiox-env.txt` files, or set the OS environment variable. See [Configuration and Profiles](scorpiox-env.md) for the full cascade: OS environment variable, active profile, project, user, global, then built-in defaults.

---

## The configuration keys

There are four keys, and which one you use depends on your provider. All of them can be set in any cascade tier — a profile file, a project or user env file, or as a real environment variable.

| Key | Values | Used by | Empty means |
|-----|--------|---------|-------------|
| `OPENAI_REASONING_EFFORT` | `low`, `medium`, `high`, `max` | OpenAI provider (and as a fallback by Codex and Copilot) | Field not sent to the model |
| `REASONING_EFFORT` | `low`, `medium`, `high`, `max` | Generic fallback for Codex and Copilot | Field not sent |
| `CODEX_REASONING_EFFORT` | `low`, `medium`, `high`, `max`, `off` | Codex provider only | Falls through to `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT` |
| `COPILOT_REASONING_EFFORT` | `low`, `medium`, `high` | Copilot provider only | Falls through to `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT` (default thinking) |

### How each provider reads the setting

**OpenAI provider** (`PROVIDER=openai`): reads `OPENAI_REASONING_EFFORT` only. When it is non-empty, the value is added to the request as `reasoning_effort`. When it is empty, nothing is sent and the server applies its own default. There is no fallback chain here — if you self-host with llama.cpp, vLLM, or SGLang, this is the only key that matters.

**Codex provider** (`PROVIDER=codex`): checks, in order, `CODEX_REASONING_EFFORT`, then `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT`. The first one that is set wins, and the value is translated to the Codex API's `reasoning.effort` field:

- `off`, `none`, or `0` — sends `none` (thinking disabled)
- `low`, `medium`, `high`, `max` — passed through as-is
- Anything else is passed through verbatim, so the server can interpret custom levels

There is one special case: if no effort key is set but `THINKING=1` is enabled, Codex sends `high` automatically.

**Copilot provider** (`PROVIDER=copilot`): checks, in order, `COPILOT_REASONING_EFFORT`, then `REASONING_EFFORT`, then `OPENAI_REASONING_EFFORT`. When set to a real level, it is sent as `reasoning_effort` on the request. Note two differences from Codex:

- `off` / `none` / `0` means the field is **omitted entirely** (the model uses its default thinking), not "none sent".
- `max` is only meaningful for Gemini models on Copilot, where it is downgraded to `high`; other models accept `low`, `medium`, `high`.
- When no key is set, the field is omitted and the model's default thinking applies.

### Quick reference: what to set

| Goal | Setting |
|------|---------|
| Reasoning over OpenAI-compatible endpoints | `OPENAI_REASONING_EFFORT=high` |
| One key that covers Codex and Copilot | `REASONING_EFFORT=high` |
| Provider-specific Codex control, including `off` | `CODEX_REASONING_EFFORT=off` |
| Provider-specific Copilot control | `COPILOT_REASONING_EFFORT=high` |
| One-off override without touching files | `OPENAI_REASONING_EFFORT=low scorpiox` |
| Disable thinking for this session only | `/reasoning_effort off` |

---

## Comparison with other harnesses

Different coding CLIs expose reasoning effort very differently, and the differences matter if you switch between them:

| Harness | How you control reasoning effort | Notes |
|---------|----------------------------------|-------|
| **SCORPIOX CODE** | Slash command (`/reasoning_effort`) plus explicit per-provider config keys | Both session-live and permanent options; the value is visible and editable as plain `KEY=VALUE` text |
| **Claude Code** | No user-facing effort control for most models; extended thinking is toggled on/off implicitly | Effort is effectively hidden — you get the model's default thinking behavior |
| **Codex CLI (OpenAI)** | Config/env-driven effort setting on reasoning models | Exposed, but no session-live slash command equivalent in the base CLI |
| **Copilot CLI** | Effort is tied to model selection and plan defaults; not a first-class user setting | Largely hidden from the user |

SCORPIOX CODE's approach is deliberately explicit: the value that reaches the wire is the value you wrote, for every provider, and the same key names work whether you set them once in a file or live in a session.

---

## Related pages

- [Configuration and Profiles](scorpiox-env.md) — the config cascade, where files live, and how values resolve.
- [OpenAI Provider](openai-provider.md) — connecting to OpenAI-compatible servers (llama.cpp, vLLM, SGLang).
- [Codex Provider](codex-provider.md) — Codex models, login, and token handling.
- [Copilot Provider](copilot-provider.md) — GitHub Copilot authentication and models.

---

Docs for SCORPIOX CODE @ 6c57b09