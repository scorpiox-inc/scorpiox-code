# Using Google Cloud Vertex AI via API Key

SCORPIOX CODE connects to Google's Gemini models on **Vertex AI** with a single Google Cloud API key. Set `PROVIDER=gemini_vertex`, supply `VERTEX_API_KEY`, and pin your model with both `MODEL` and `VERTEX_MODEL` — that is the whole setup. You get direct enterprise GCP billing, dedicated quotas, and none of the consumer OAuth flows.

Docs for SCORPIOX CODE @ `6c57b09`.

> **The whole idea in one line:** with `PROVIDER=gemini_vertex` and a `VERTEX_API_KEY`, every request goes to the project-less Vertex AI publisher endpoint and bills your Google Cloud account — no OAuth, no login flow, no browser.

---

## When to use this provider

| Scenario | Why the Vertex AI provider |
|----------|---------------------------|
| **Your organization bills through GCP** | Requests hit Vertex AI directly and count against your Google Cloud billing account, with dedicated enterprise quotas. |
| **You want API-key auth, not OAuth** | A `VERTEX_API_KEY` is the only credential. No device-code sign-in, no token refresh, no credential files. |
| **You need stable, per-account quotas** | Enterprise quotas are not shared with a consumer subscription; each account/key gets its own allowance. |
| **You rotate several GCP accounts** | Named profiles (`/profile`, `/use`) swap the key and model together, mid-session, safely. |

If you instead sign in with a **Google/Antigravity subscription** (consumer OAuth quota, the `supergoogle-*` style allowance), that is a different provider: see the [Antigravity provider](../abaad58/en/antigravity-provider.md). The two are different billing models for overlapping models — subscription versus metered API.

---

## The headline: three keys

Everything is a `KEY=VALUE` pair in the [configuration cascade](scorpiox-env.md). Put this in your user or project `scorpiox-env.txt`:

```
PROVIDER=gemini_vertex
VERTEX_API_KEY=your-google-cloud-api-key
MODEL=gemini-3.7-flash
VERTEX_MODEL=gemini-3.8-flash
```

That is it. No login command, no token files.

### Why set both `MODEL` and `VERTEX_MODEL`

SCORPIOX CODE resolves models in tiers:

- **`MODEL`** is the generic model slot every provider understands. It also accepts friendly aliases: `opus`/`pro` map to the top Gemini tier, `sonnet`/`flash` to the fast tier, `haiku` to the smallest.
- **`VERTEX_MODEL`** is the provider-specific slot — the exact Vertex AI model ID actually sent to Google.

Setting **both** removes all ambiguity: `MODEL` keeps generic tooling, aliases, and per-profile overrides working, while `VERTEX_MODEL` pins the precise Vertex AI model ID (for example `gemini-3.7-flash` or `gemini-3.8-flash`). With only one of them set, a profile switch or an alias can silently change which model you hit. With both, the choice is deterministic.

### Configuration keys

All keys can live in any cascade tier of `scorpiox-env.txt`, in a named profile, or as OS environment variables. See [Configuration and Profiles](scorpiox-env.md) for the full cascade and precedence rules.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `PROVIDER` | choice | *(unset)* | Set to `gemini_vertex` to activate this provider. |
| `VERTEX_API_KEY` | text | *(empty)* | Your Google Cloud API key. Sent as the `?key=` parameter on the project-less Vertex AI publisher endpoint. **Required.** |
| `MODEL` | text | *(unset)* | Generic model slot. Accepts aliases (`opus`, `sonnet`, `haiku`) or full `gemini-*` IDs, which pass through unchanged. |
| `VERTEX_MODEL` | text | `gemini-3.1-pro-preview` | The exact Vertex AI model ID sent to Google, e.g. `gemini-3.7-flash` or `gemini-3.8-flash`. Set it explicitly for reliable model selection. |
| `VERTEX_MAX_RETRIES` | number | `5` | Retry attempts for transient errors (429, 500, 503, 529). Inside SCORPIOX CODE with agent retries enabled this defaults to `1` unless you override it here. |

> **Never commit your key.** Keep `VERTEX_API_KEY` in a user-level config or profile that is not checked into version control. Documentation, screenshots, and logs should never show it.

---

## Choosing and switching a model

Full `gemini-*` IDs pass straight through to Vertex AI — nothing is rewritten. Friendly aliases are mapped to tiers:

| You write | Vertex AI model ID used |
|-----------|------------------------|
| `opus` or `pro` | top Gemini tier (pro class) |
| `sonnet` or `flash` | fast Gemini tier |
| `haiku` | smallest flash-lite tier |
| `gemini-3.7-flash`, `gemini-3.8-flash`, ... | passed through exactly |

- **For the session:** use `-m <name>` on the command line.
- **To persist a choice:** write `MODEL` (and `VERTEX_MODEL`) into your `scorpiox-env.txt`, or into a named profile.

### Inspecting what your key can see

The `scorpiox-vertex-models` CLI lists the Gemini models your credentials can reach, with raw JSON output:

```
scorpiox-vertex-models                  # list all models
scorpiox-vertex-models gemini-3.7-flash # details for one model
scorpiox-vertex-models --profile <name> # use a named profile's credentials
scorpiox-vertex-models --help           # usage
```

Use it to confirm the exact model IDs your account supports before pinning `VERTEX_MODEL`, and to check whether a newer `gemini-3.8-flash` generation is available to your key.

---

## Multi-account rotation with profiles

A **profile** is a `KEY=VALUE` file under `scorpiox-env/<name>.txt` that sets the provider, model, and endpoint as one unit. This is the natural home for rotating multiple Google Cloud accounts: each account gets its own profile with its own `VERTEX_API_KEY` and pinned models.

Create a profile per account:

```
# scorpiox-env/work.txt
PROVIDER=gemini_vertex
VERTEX_API_KEY=<work-account key>
MODEL=gemini-3.7-flash
VERTEX_MODEL=gemini-3.7-flash

# scorpiox-env/personal.txt
PROVIDER=gemini_vertex
VERTEX_API_KEY=<personal-account key>
MODEL=gemini-3.8-flash
VERTEX_MODEL=gemini-3.8-flash
```

Then switch at runtime, mid-session:

```
/use            # list all profiles, showing which is active
/use work       # hot-swap to the work account
/use personal   # hot-swap to the personal account
/use off        # back to no profile
```

Profile switches are queued and applied at a safe point before the next provider request — you never lose an in-flight response. The same rotation pattern works for load-spreading across accounts: alternate `/use` between profiles when one account's quota is throttling.

Naming profiles `gemini-vertex-flash-*` (for example `gemini-vertex-flash-work` and `gemini-vertex-flash-personal`) makes it obvious at a glance that a profile is a Vertex AI flash-tier account and which model generation it pins.

---

## Vertex AI API key vs. the consumer OAuth path

The Vertex AI provider and the Antigravity/Google OAuth providers (`supergoogle-*` allowance) look similar from the inside — both run Gemini — but they are different billing and quota worlds:

| | **Vertex AI API key** (`gemini_vertex`) | **Antigravity / Google OAuth** |
|---|----------------------------------------|--------------------------------|
| **Credential** | Google Cloud API key (`VERTEX_API_KEY`) | OAuth login, stored tokens |
| **Billing** | Your GCP account, metered per token | Your consumer subscription allowance |
| **Quota** | Dedicated enterprise quotas per key/account | Shared consumer-tier quota |
| **Setup** | One key in a config file | Sign-in flow, token refresh |
| **Rotation** | Per-profile keys, `/use` to swap | Account login |

Rule of thumb: **you have a Google Cloud API key and enterprise billing → `gemini_vertex`. You have a consumer Google/antigravity subscription → the OAuth providers.**

There is also an OAuth-based Vertex path (`PROVIDER=gcloud_vertex`) for organizations that must authenticate with Google Cloud Application Default Credentials instead of a key; it is out of scope for this page.

---

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| `401` / authentication errors | `VERTEX_API_KEY` is set and not expired or revoked; no stray quotes around the value. |
| `404` / model not found | The model ID does not exist for your key. Run `scorpiox-vertex-models` and pin an ID it reports. |
| Quota errors (`429`) despite headroom | You may be on the OAuth path, not the API-key path: confirm `PROVIDER=gemini_vertex`. |
| Wrong model running | You set only one of `MODEL` / `VERTEX_MODEL`. Set both, as shown above. |
| Too many retries on transient errors | Raise `VERTEX_MAX_RETRIES` (default `5`; effectively `1` under agent retries unless overridden). |

---

Docs for SCORPIOX CODE @ `6c57b09`.