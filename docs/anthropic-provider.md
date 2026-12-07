# Direct Anthropic API & Custom Endpoints in SCORPIOX CODE

Already have an Anthropic API key from the console? Or a gateway in front of a Messages-API-compatible backend — a corporate proxy, a self-hosted relay, or a regional endpoint? Then the **Anthropic provider** is your path: `PROVIDER=anthropic` talks the Anthropic Messages API directly, authenticated with a simple API key instead of an OAuth subscription. No browser login, no token refresh daemon — one key, optionally one URL, done.

This page covers the four authentication modes, how to configure each, model selection and overrides, and how this provider differs from the Claude Code CLI and Google Cloud Claude providers.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** set `PROVIDER=anthropic`, pick an auth mode with `ANTHROPIC_AUTH_PROVIDER`, supply the matching key (and URL, if the endpoint is custom), and SCORPIOX CODE signs every request with `x-api-key`.

---

## When to use this provider

| Scenario | Why the Anthropic provider fits |
|----------|--------------------------------|
| **You have an Anthropic console API key** | Direct, metered pay-per-token access with no OAuth flow |
| **You run a proxy or gateway** | Point `ANTHROPIC_API_URL` at it; any Messages-API-compatible endpoint works |
| **Headless or CI environments** | API-key auth needs no interactive login — export the key and run |
| **You want control over the exact endpoint** | Full URL control, including the Messages API path |

If instead you want to draw on a Claude subscription (Claude Pro/Max), use the Claude Code provider (`PROVIDER=claude_code`), which authenticates with OAuth. For Claude models metered through a Google account, use `PROVIDER=google_claude`. See [comparing the three Claude paths](#claude-code-vs-google-cloud-claude-vs-direct-api-key) below.

---

## The four authentication modes

`ANTHROPIC_AUTH_PROVIDER` selects how SCORPIOX CODE authenticates and which endpoint it targets:

| Mode | Endpoint | Key setting | Notes |
|------|----------|-------------|-------|
| `official` | `https://api.anthropic.com/v1/messages` | `ANTHROPIC_API_KEY` | Direct Anthropic API. The default mode. |
| `custom` | Whatever you set in `ANTHROPIC_API_URL` | `ANTHROPIC_API_KEY` + `ANTHROPIC_API_URL` | Proxies, gateways, self-hosted Messages-API endpoints. |
| `zai` | `https://api.z.ai/api/anthropic/v1/messages` | `ANTHROPIC_ZAI_KEY` | Z.AI proxy; model requests are mapped to `glm-5`. |
| `antigravity` | Configured via `ANTHROPIC_ANTIGRAVITY_URL` | `ANTHROPIC_ANTIGRAVITY_KEY` | Antigravity proxy; short model names map to thinking-variant model IDs. |

All four speak the same wire protocol — the Anthropic Messages API with an `x-api-key` header — which is why the mode is just a key-and-URL choice.

---

## Configure it

### The guided way: `scorpiox-anthropic-login`

The fastest path is the setup wizard:

```
scorpiox-anthropic-login
```

It asks a handful of questions, validates as it goes, and writes a ready-to-use profile:

1. **Auth variant** — official, custom URL, Z.AI, or Antigravity.
2. **API key** — masked input, written with `0600` permissions.
3. **Custom URL** — only asked for the `custom` mode; must end in a Messages-API path.
4. **Model** — fetched live from `{origin}/v1/models` where reachable (official api.anthropic.com and most proxies list models), so typos are impossible; typing by hand also works, defaulting to `sonnet`.
5. **Live test** — one tiny completion is sent through the exact final configuration before anything is saved.
6. **Profile written** — activate it with `/profile anthropic`, or give the wizard its own name: `scorpiox-anthropic-login --name <profile>`.

There is no OAuth anywhere in this flow: Claude *account* sign-in belongs to the Claude Code provider. This wizard configures API-key setups only.

### The manual way: `scorpiox-env.txt`

Every setting is a `KEY=VALUE` line in a `scorpiox-env.txt` file — see [Configuration and Profiles](scorpiox-env.md) for the full cascade (global, user, project, and profile layers). A minimal official-API file is two lines:

```
# ~/.claude/scorpiox-env.txt
PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
```

A custom-endpoint file adds one URL:

```
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=custom
ANTHROPIC_API_URL=https://gateway.internal.example.com/v1/messages
ANTHROPIC_API_KEY=sk-ant-...
```

The keys you are most likely to touch:

| Key | Meaning | Default |
|-----|---------|---------|
| `PROVIDER` | Set to `anthropic` to activate this backend | — |
| `ANTHROPIC_AUTH_PROVIDER` | `official`, `custom`, `zai`, or `antigravity` | `official` |
| `ANTHROPIC_API_KEY` | API key for official and custom modes | empty |
| `ANTHROPIC_API_URL` | Full Messages-API URL (used in `custom` mode) | `https://api.anthropic.com/v1/messages` |
| `ANTHROPIC_ZAI_KEY` / `ANTHROPIC_ZAI_URL` | Z.AI proxy credentials and endpoint | `https://api.z.ai/api/anthropic/v1/messages` |
| `ANTHROPIC_ANTIGRAVITY_KEY` / `ANTHROPIC_ANTIGRAVITY_URL` | Antigravity proxy credentials and endpoint | empty |
| `MODEL` | Short alias (`opus`, `sonnet`, `haiku`) or a full model ID | `sonnet` |
| `STREAMING` | `1` = server-sent events streaming | `0` |
| `THINKING` | `1` = extended thinking enabled | `1` |
| `ANTHROPIC_SYSTEM_PROMPT` | Override the built-in system prompt | built-in |

In `custom` mode, `ANTHROPIC_API_URL` is the complete request URL, including the `/v1/messages` path — not just an origin.

Never commit API keys to a project-level environment file; keep them in your user-level file or in real environment variables.

---

## Choosing a model

`MODEL` accepts two forms:

- **Short aliases** — `opus`, `sonnet`, `haiku`. These resolve to specific pinned model versions (at this commit: Opus resolves to `claude-opus-4-6`, Sonnet to `claude-sonnet-4-6`, Haiku to `claude-haiku-4-5-20251001`). Aliases are stable across releases in the sense that you never edit config when a new point release lands.
- **Full model IDs** — passed through exactly as written, so you can pin any version your endpoint offers, including models not covered by an alias.

If your endpoint serves different versions than the pinned defaults, you can override what each alias resolves to without changing `MODEL`:

```
CLAUDE_MODEL_OPUS_ID_OVERRIDE=claude-opus-4-5
CLAUDE_MODEL_SONNET_ID_OVERRIDE=claude-sonnet-4-5-20250514
CLAUDE_MODEL_HAIKU_ID_OVERRIDE=claude-haiku-4-5
```

Overrides apply only when you use an alias (`-m opus` and friends); full model IDs always pass through untouched.

The `zai` and `antigravity` modes map model names on the wire themselves: Z.AI routes every request to `glm-5`, and Antigravity maps the short aliases to its thinking-variant model IDs (`claude-opus-4-5-thinking`, `claude-sonnet-4-5-thinking`). You still write the short alias; the mapping happens automatically.

---

## Claude Code vs. Google Cloud Claude vs. direct API key

SCORPIOX CODE offers three Claude paths. They reach overlapping models through completely different billing and auth models:

| | `claude_code` | `google_claude` | `anthropic` |
|---|---|---|---|
| **What you authenticate with** | Claude subscription via OAuth | Google account OAuth (AI Pro subscription) | Anthropic API key (`x-api-key`) |
| **Billing** | Your Claude subscription allowance | Your Google subscription | Pay-per-token against your Anthropic (or proxy) account |
| **Endpoint** | Anthropic API, OAuth Bearer token | Google's Cloud Code backend | Any Messages-API URL you choose |
| **Login tool** | `scorpiox-claudecode-login` | Google OAuth flow | `scorpiox-anthropic-login` |
| **Best for** | Subscription holders who want predictable monthly cost | Google AI Pro subscribers | Metered API access, proxies, and full endpoint control |

Practical guidance:

- **Have a Claude subscription?** Use `PROVIDER=claude_code` and let the subscription cover you.
- **Have an Anthropic console key, or a gateway?** Use `PROVIDER=anthropic` — this page.
- **Have a Google AI Pro subscription?** Use `PROVIDER=google_claude` to run Claude models through Google's backend.

You can keep all three configured as named profiles and switch per project with `/profile` or per session with `/use`.

---

## Verifying the connection

Before starting a session, you can prove the whole path with plain `curl`:

```
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model":"claude-sonnet-4-6","max_tokens":16,"messages":[{"role":"user","content":"ping"}]}'
```

If that answers, SCORPIOX CODE will too — it makes the same call under the hood. Inside a session, `/config` shows the active provider keys, and the wizard's live test exercises one real completion end to end before the profile is saved.

---

## Quick reference

```
scorpiox-anthropic-login              # guided setup: pick mode, test, write profile
/profile anthropic                    # activate the profile the wizard wrote
```

```
# Direct official API — two lines
PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Custom gateway — three settings
PROVIDER=anthropic
ANTHROPIC_AUTH_PROVIDER=custom
ANTHROPIC_API_URL=https://gateway.internal.example.com/v1/messages
ANTHROPIC_API_KEY=sk-ant-...
```

That is the whole surface. One provider key, one auth mode, one URL when you need it — and any Anthropic Messages API endpoint becomes the engine behind SCORPIOX CODE.