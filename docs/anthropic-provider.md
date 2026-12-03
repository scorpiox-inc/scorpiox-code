# Direct Anthropic API & Custom Endpoints in SCORPIOX CODE

Have an Anthropic API key and want to pay per token instead of using a subscription? Or running an Anthropic-compatible proxy and need to point SCORPIOX CODE at a custom endpoint? The **Anthropic provider** (`PROVIDER=anthropic`) does both. It talks the Anthropic Messages API directly with a plain `x-api-key` header, and lets you retarget the endpoint to almost anything that speaks the same protocol — Anthropic's own API, a self-hosted gateway, or a third-party proxy.

This page is the full how-to: the four authentication modes (`official`, `custom`, `zai`, `antigravity`), the keys that make each one work, how to point at a custom endpoint, how model selection and overrides resolve, and where this provider sits relative to the Claude Code subscription provider and the Google Cloud Claude provider.

Docs for SCORPIOX CODE @ `b978da9`.

---

## When to use this provider

| Scenario | Example |
|----------|---------|
| **You have an Anthropic API key** | `sk-ant-...` from the Anthropic Console, billed per token |
| **You run an Anthropic-compatible endpoint** | A gateway, proxy, or self-hosted server that speaks the Messages API |
| **You want to route through a third-party proxy** | Z.AI or an Antigravity-style relay with its own key and URL |
| **You want full control of the endpoint** | Pick the exact URL and the exact model ID that goes on the wire |

If you are instead signing in with a **subscription** rather than a key, that is a different provider: the [Claude Code provider](claude-code-provider.md) (`PROVIDER=claude_code`, OAuth session login) or the Google Cloud Claude provider (`PROVIDER=google_claude`). Those draw on an account allowance. The Anthropic provider is for **endpoints you address directly with a key**.

> **Key, not subscription.** The Anthropic provider authenticates with an `ANTHROPIC_API_KEY` sent as an `x-api-key` header and bills per token against that key. It does **not** run an OAuth login and does **not** draw on a Claude or Claude Code seat.

---

## The headline: the keys

Everything is a `KEY=VALUE` pair in the [configuration cascade](scorpiox-env.md). To activate the provider against the official Anthropic API you only ever need:

```
PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

That is the whole thing for `api.anthropic.com`. Add `ANTHROPIC_API_URL` when you point at a custom endpoint, and switch `ANTHROPIC_AUTH_PROVIDER` when you use a proxy mode. Every key below can live in any cascade tier of `scorpiox-env.txt`, in a named profile, or as an OS environment variable — see [Configuration Cascade and Environment Profiles](scorpiox-env.md) for the full precedence rules.

### Configuration keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `PROVIDER` | choice | *(unset)* | Set to `anthropic` to activate this provider. |
| `ANTHROPIC_AUTH_PROVIDER` | choice | `official` | `official`, `custom`, `zai`, or `antigravity`. Selects the auth mode (see [Auth provider modes](#auth-provider-modes)). |
| `ANTHROPIC_API_KEY` | text | *(empty)* | The API key for `official` and `custom` modes. Also used as the **fallback key** in `zai` and `antigravity` modes when their dedicated key is empty. Also read from the OS environment variable of the same name. **Required** unless a proxy key is set. |
| `ANTHROPIC_API_URL` | text | `https://api.anthropic.com/v1/messages` | The full Messages endpoint. Used in `custom` mode; also the fallback base for `official` mode. |
| `ANTHROPIC_ZAI_KEY` | text | *(empty)* | Key for the `zai` mode. Falls back to `ANTHROPIC_API_KEY` if empty. |
| `ANTHROPIC_ZAI_URL` | text | `https://api.z.ai/api/anthropic/v1/messages` | Endpoint for the `zai` mode. |
| `ANTHROPIC_ANTIGRAVITY_KEY` | text | *(empty)* | Key for the `antigravity` mode. Falls back to `ANTHROPIC_API_KEY` if empty. |
| `ANTHROPIC_ANTIGRAVITY_URL` | text | *(none)* | Endpoint for the `antigravity` mode. **No default** — you must set it for this mode to work. |
| `MODEL` | text | `sonnet` | The model to run — a short alias (`opus`, `sonnet`, `haiku`) or a full model ID. See [Choosing a model](#choosing-a-model). |
| `CLAUDE_MODEL_OPUS_ID_OVERRIDE` / `CLAUDE_MODEL_SONNET_ID_OVERRIDE` / `CLAUDE_MODEL_HAIKU_ID_OVERRIDE` | text | *(empty)* | Pin a specific model version to an alias. See [Model overrides](#model-overrides). |
| `STREAMING` | choice | `0` | `0` = single response, `1` = stream tokens. |
| `THINKING` / `THINKING_BUDGET` | choice / number | `1` / `10000` | Extended-thinking toggle and token budget. |

> **No login binary here.** Unlike the Claude Code and Grok providers, there is no `scorpiox-*-login` helper for the Anthropic provider. There is nothing to sign in to — you supply a key (or point at a proxy that does the billing for you). Configuration is a set of keys, not a login.

---

## Auth provider modes

`ANTHROPIC_AUTH_PROVIDER` decides which key is used and which URL is hit. The default is `official`. If the value is empty or unrecognized, `official` is used.

| Mode | Key used | Endpoint used | Model behavior |
|------|----------|---------------|----------------|
| `official` (default) | `ANTHROPIC_API_KEY` | `ANTHROPIC_API_URL`, defaulting to `https://api.anthropic.com/v1/messages` | Aliases resolve to the compiled Claude IDs (see below) |
| `custom` | `ANTHROPIC_API_KEY` | `ANTHROPIC_API_URL` (your custom endpoint) | Aliases resolve to the compiled Claude IDs |
| `zai` | `ANTHROPIC_ZAI_KEY`, falling back to `ANTHROPIC_API_KEY` | `ANTHROPIC_ZAI_URL`, defaulting to `https://api.z.ai/api/anthropic/v1/messages` | **All models map to `glm-5`** — the alias you set is rewritten before the request is built |
| `antigravity` | `ANTHROPIC_ANTIGRAVITY_KEY`, falling back to `ANTHROPIC_API_KEY` | `ANTHROPIC_ANTIGRAVITY_URL` (**must be set**) | Aliases map to `*thinking` variants (see [Model behavior by mode](#model-behavior-by-mode)) |

### `official` — the Anthropic API

The default. Point nothing extra; just supply the key. The endpoint defaults to Anthropic's own Messages API:

```
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=official
ANTHROPIC_API_KEY=sk-ant-...
MODEL=sonnet
```

### `custom` — a custom endpoint

Same key shape, but you decide the URL. This is the mode for a self-hosted or internal Anthropic-compatible gateway — a load-balancer front, a corporate relay, a test double. The URL is the **full** endpoint including the `/v1/messages` path, because it is sent as-is:

```
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=custom
ANTHROPIC_API_KEY=your-gateway-key
ANTHROPIC_API_URL=https://llm-gateway.internal.example.com/v1/messages
MODEL=sonnet
```

> **The URL is a full endpoint, not an origin.** Unlike the OpenAI provider's `OPENAI_BASE_URL` (an origin with no path), `ANTHROPIC_API_URL` must include the complete path — `https://api.anthropic.com/v1/messages` is the reference shape. A missing `/v1/messages` is the most common custom-endpoint misconfiguration.

### `zai` — the Z.AI proxy

Z.AI relays Anthropic requests behind a single model. Set the Z.AI key (or reuse `ANTHROPIC_API_KEY`), and the endpoint defaults to Z.AI's Anthropic-compatible path:

```
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=zai
ANTHROPIC_ZAI_KEY=sk-...
# ANTHROPIC_ZAI_URL defaults to https://api.z.ai/api/anthropic/v1/messages
```

In this mode every request is rewritten to model `glm-5` regardless of the alias you set. The alias still selects the *intent*, but the on-the-wire model ID is fixed.

### `antigravity` — the Antigravity proxy

Antigravity uses its own key and endpoint, and a different set of model IDs. There is **no default URL** for this mode, so you must set `ANTHROPIC_ANTIGRAVITY_URL`:

```
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=antigravity
ANTHROPIC_ANTIGRAVITY_KEY=your-key
ANTHROPIC_ANTIGRAVITY_URL=https://your-antigravity-endpoint/v1/messages
MODEL=sonnet
```

If the Antigravity URL is empty, the provider stops and reports that it is not configured rather than guessing a default.

---

## Choosing a model

`MODEL` accepts either a short alias or a full model ID. In the `official` and `custom` modes the aliases resolve to these compiled-in IDs at this commit:

| `MODEL` value | Resolves to |
|---------------|-------------|
| *(empty)* | `claude-sonnet-4-6` (the provider default `sonnet`) |
| `opus` | `claude-opus-4-6` |
| `sonnet` | `claude-sonnet-4-6` |
| `haiku` | `claude-haiku-4-5-20251001` |
| any full `claude-*` ID | passed through as-is |

A value that is not one of the three aliases — for example `claude-opus-4-6` or any other full ID you type — is sent to the endpoint unchanged. That is how you run a model version that the compiled defaults do not know about, without editing anything.

### Model overrides

You can pin a specific version to each alias with the override keys:

- `CLAUDE_MODEL_OPUS_ID_OVERRIDE`
- `CLAUDE_MODEL_SONNET_ID_OVERRIDE`
- `CLAUDE_MODEL_HAIKU_ID_OVERRIDE`

When set, the override replaces the compiled-in ID for that alias. Full model IDs that you pass in `MODEL` are **not** overridden — they pass through as-is. Leave the override empty to use the compiled default.

### Model behavior by mode

The alias-to-ID mapping depends on the auth provider:

| Mode | `opus` | `sonnet` | `haiku` | Full ID |
|------|--------|----------|---------|---------|
| `official` / `custom` | `claude-opus-4-6` | `claude-sonnet-4-6` | `claude-haiku-4-5-20251001` | passed through |
| `antigravity` | `claude-opus-4-5-thinking` | `claude-sonnet-4-5-thinking` | `claude-sonnet-4-5-thinking` | passed through |
| `zai` | `glm-5` | `glm-5` | `glm-5` | `glm-5` (all requests) |

Switch models at runtime without editing any file using the in-session `/model` command, or set a standing default in your profile.

---

## Anthropic provider vs. the other Claude paths

It is easy to confuse the three because they all run Claude models. Here is the difference:

| | **Anthropic provider** (this page) | **Claude Code provider** | **Google Cloud Claude provider** |
|---|---|---|---|
| `PROVIDER` value | `anthropic` | `claude_code` | `google_claude` |
| **Authentication** | `ANTHROPIC_API_KEY` sent as `x-api-key` | OAuth session login (`scorpiox-claudecode-login`) | Google OAuth (Cloud Code / Vertex session) |
| **Billing** | Pay-per-token API usage on your key | Your Claude / Claude Code subscription allowance | Your Google Cloud / AI plan |
| **Endpoint** | `ANTHROPIC_API_URL` (default `api.anthropic.com/v1/messages`) | `api.anthropic.com/v1/messages?beta=true` (or the SCORPIOX proxy) | Google's Claude endpoint |
| **Model key** | `MODEL` | `MODEL` | `GOOGLE_CLAUDE_MODEL` |
| **Login binary** | none | `scorpiox-claudecode-login` | Google Cloud login |
| **Best for** | Pay-as-you-go API access and custom endpoints | People who already pay for Claude / Claude Code | People on a Google Cloud Claude plan |

Rule of thumb: **API key or custom endpoint → `anthropic`. A Claude / Claude Code seat → `claude_code`. A Google Cloud Claude plan → `google_claude`.**

The Anthropic and Claude Code providers both hit Anthropic's Messages API, but with different credentials and different billing. The Anthropic provider is the one that can also be redirected to a non-Anthropic URL via `ANTHROPIC_API_URL` or a proxy mode.

---

## Gotchas

- **`ANTHROPIC_API_URL` is a full endpoint, not an origin.** It includes the path — the reference value is `https://api.anthropic.com/v1/messages`. This is the opposite convention from the OpenAI provider's `OPENAI_BASE_URL`, which is an origin with no path. A missing `/v1/messages` is the most common custom-endpoint failure.
- **`antigravity` has no default URL.** You must set `ANTHROPIC_ANTIGRAVITY_URL`. If it is empty, the provider reports the URL as unconfigured instead of guessing.
- **Proxy keys fall back to `ANTHROPIC_API_KEY`.** In `zai` and `antigravity` modes, if the dedicated key (`ANTHROPIC_ZAI_KEY` / `ANTHROPIC_ANTIGRAVITY_KEY`) is empty, the provider uses `ANTHROPIC_API_KEY`. Set the dedicated key deliberately — an "empty" fallback is easy to miss.
- **`zai` rewrites every model to `glm-5`.** The alias you set in `MODEL` is intent-only; the on-the-wire ID is always `glm-5` in that mode.
- **`antigravity` aliases map to `*thinking` variants.** `sonnet` and `haiku` both become `claude-sonnet-4-5-thinking`; only `opus` becomes `claude-opus-4-5-thinking`.
- **`MODEL` defaults to `sonnet`.** If you leave it unset, SCORPIOX CODE asks for `claude-sonnet-4-6`. Set it to a model the endpoint actually serves, or pass a full model ID.
- **The OS environment variable wins.** An `ANTHROPIC_API_KEY` exported in your shell beats any value in a file — useful for one-off runs, but easy to forget.
- **Traffic is logged.** Requests and responses are written under `.scorpiox/traffics/providers/anthropic/` for inspection. See [Traffic Logging](traffic-logging.md).

---

## Quick reference

| Goal | What to set |
|------|-------------|
| Official Anthropic API | `PROVIDER=anthropic` + `ANTHROPIC_API_KEY` |
| Custom endpoint | `+ ANTHROPIC_AUTH_PROVIDER=custom` + `ANTHROPIC_API_URL` |
| Z.AI proxy | `+ ANTHROPIC_AUTH_PROVIDER=zai` + `ANTHROPIC_ZAI_KEY` |
| Antigravity proxy | `+ ANTHROPIC_AUTH_PROVIDER=antigravity` + `ANTHROPIC_ANTIGRAVITY_KEY` + `ANTHROPIC_ANTIGRAVITY_URL` |
| Pick a model | `MODEL=sonnet` (or `opus` / `haiku` / a full ID) |
| Pin a version | `CLAUDE_MODEL_*_ID_OVERRIDE` |
| Switch mid-session | `/model <name>` |

Pick your mode, set the key (and URL where there is no default), choose a model, and go.
