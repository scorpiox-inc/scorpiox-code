# Using OpenCode Zen Subscription in SCORPIOX CODE

Have an OpenCode Zen account with access to contributor and free models? You can use it directly in SCORPIOX CODE. The **OpenCode provider** signs you in with the same OAuth device-code login the OpenCode console uses, then runs requests against OpenCode's inference backend — including the $0.00 contributor/free-tier models. No API key to manage, no per-token billing on the free models.

This page walks through the **device-code login**, where your credentials live, how the token stays fresh, how to switch profiles and models, and how the free-tier tool fingerprint works.

Docs for SCORPIOX CODE @ `656a040`.

---

## When to use this provider

| Scenario | Example |
|----------|---------|
| **You have an OpenCode Zen account** | Free Models and contributor models included with your account |
| **You want $0.00 inference** | `muse-spark-1.3-contributor-free`, `muse-spark-1.2-contributor-free`, `nemotron-3.5-lightning-free`, and other free models |
| **You don't want an API key** | Sign in once; SCORPIOX CODE handles the token for you |
| **You work over SSH or headless** | The device flow completes in a browser on any device — no localhost redirect |

If you'd rather pay per token with your own API key, use the API-key providers instead — see [Using the OpenAI Provider](openai-provider.md). For subscription sign-ins to other services, see [Using GitHub Copilot CLI Subscription in SCORPIOX CODE](copilot-provider.md) and [Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE](codex-provider.md).

> **Subscription, not API key.** The OpenCode provider authenticates with OAuth device-code login and draws on your OpenCode account, including its free-tier models. It is a different billing model from a metered API key.

---

## Step 1 — Sign in with the device-code flow

Run the login helper:

```bash
scorpiox-opencode-login
```

This starts OpenCode's **device authorization flow**. SCORPIOX CODE prints a link and a one-time code:

```
====================================================
 OpenCode Zen Device Authorization
====================================================

Open this link to approve login:
  https://opencode.ai/console/device?...

Code: XXXX-XXXX

Waiting for approval in browser...
```

Do exactly what it asks:

1. **Open the URL** in a browser on any device — including your phone.
2. **Sign in to your OpenCode account** and approve the device.
3. SCORPIOX CODE polls in the background and completes automatically the moment you approve.

Approval can take any device: nothing listens on your local machine, so this works over SSH and in containers. Device codes are time-limited — if the code expires before you approve, just run the command again.

Useful options:

| Option | Effect |
|--------|--------|
| `scorpiox-opencode-login --force` | Replace credentials that already exist on this machine |

On success, SCORPIOX CODE looks up your organization and writes your credentials to:

```
~/.config/opencode/auth.json
```

That file holds your access token, refresh token, and expiry — the same location the OpenCode tooling uses, so one sign-in serves everything on the machine. Login also drops a ready-made profile file, `superopencode`, next to your other profiles (see [switching profiles](#switching-profiles-profile-vs-use)).

---

## Step 2 — Configure and use the provider

The OpenCode provider is selected with one setting:

```
PROVIDER=opencode
```

The essentials you can put in `~/.claude/scorpiox-env.txt` or in a profile:

| Setting | Default | Purpose |
|---------|---------|---------|
| `OPENCODE_MODEL` | `muse-spark-1.3-contributor-free` | The model your requests run against |
| `OPENCODE_TOKEN_SOURCE` | `local` | Where SCORPIOX CODE gets the token: `local` reads `~/.config/opencode/auth.json` (or `OPENCODE_TOKEN` from the environment); `tcp` and `remote` fetch it from a token server |
| `OPENCODE_ORG_ID` | (auto) | Your OpenCode organization; discovered automatically at login |
| `OPENCODE_BASE_URL` | OpenCode inference endpoint | Override only if you need a different endpoint |
| `OPENCODE_SESSION_ID` | auto-generated | Optional stable session identifier |
| `OPENCODE_FREE_TIER_TOOLS` | `0` | Injects `bash` + `read` decoy tools for the free-tier fingerprint (see below) |

To see which models your account can reach, run:

```bash
scorpiox-opencode-models
```

It lists every model with its cost, context window, and whether it supports reasoning. Add `--json` for machine-readable output, or `--profile <name>` to use a specific profile's settings. Free models are marked **Free** ($0.00).

To check your account status and free-model quota, run:

```bash
scorpiox-opencode-usage
```

It reports your account, organization, authentication status, and the free models with their context sizes and pricing.

---

## Token persistence and refresh

Once you sign in, you should not think about tokens again:

- **Persistence.** The access token, refresh token, and expiry live in `~/.config/opencode/auth.json`. They survive restarts — you do not sign in again each session.
- **Refresh.** Before requests go out, SCORPIOX CODE resolves the token through the token helper (`scorpiox-opencode-fetchtoken -config`), which reads the stored credentials according to `OPENCODE_TOKEN_SOURCE` and returns a fresh access token. Expiry is tracked, so an expiring token is refreshed rather than sent stale.
- **Environment override.** If `OPENCODE_TOKEN` (or `OPENCODE_CONSOLE_TOKEN`) is set in the environment, it takes precedence over the stored file — handy for CI and scripting.
- **Central token servers.** If your team runs a token server, set `OPENCODE_TOKEN_SOURCE=tcp` (with `TCP_HOST`, `TCP_PORT`, `TCP_API_KEY`) or use the remote HTTP source, and every machine fetches the token centrally instead of storing it locally.

To verify token resolution from the command line:

```bash
scorpiox-opencode-fetchtoken -local    # read ~/.config/opencode/auth.json
scorpiox-opencode-fetchtoken -config   # honor OPENCODE_TOKEN_SOURCE
```

It prints a small JSON object with the access token, organization ID, and expiry — useful for debugging, nothing more.

---

## The free-tier tool fingerprint (`OPENCODE_FREE_TIER_TOOLS`)

OpenCode's free tier accepts requests that present a specific tool shape: a small `bash` + `read` tool set. If your SCORPIOX CODE session runs with tools disabled, the request's tool list can fail that fingerprint check.

`OPENCODE_FREE_TIER_TOOLS=1` tells SCORPIOX CODE to always advertise a minimal `bash` and `read` tool pair on free-tier requests so the gate accepts them, even when your session has no tools enabled:

```
OPENCODE_FREE_TIER_TOOLS=1
```

The default is `0` (off). When your session has tools enabled, the real tool set is sent as usual and the setting changes nothing — it only fills in when the tool list would otherwise be empty.

---

## Switching profiles: `/profile` vs `/use`

SCORPIOX CODE profiles are named sets of settings. Two commands switch between them:

| Command | Behavior |
|---------|----------|
| `/profile <name>` | Switches the **saved** configuration to that profile — persists into future sessions. Turn it off with `/profile off`. |
| `/use <name>` | Switches to a profile **for this session only** — nothing is written; the next session returns to your saved profile. |

Typical OpenCode flows:

- Login created the `superopencode` profile for you. Make it your default: `/profile superopencode`.
- You want OpenCode free models just for one task: `/use superopencode`, then carry on — your normal configuration is untouched afterwards.
- Per-repo setup: keep a project-level profile that sets `PROVIDER=opencode` and a specific `OPENCODE_MODEL`, and activate it when you enter that repository.

See [Configuration and Profiles](scorpiox-env.md) for the full rules on where profile files live and how they stack.

---

## OpenCode subscription vs. the API-key provider

These look similar in configuration but are different billing models:

| | OpenCode provider (`PROVIDER=opencode`) | API-key providers |
|---|---|---|
| **Authentication** | One OAuth device-code sign-in | An API key such as `OPENAI_API_KEY` |
| **Cost** | Free contributor models at $0.00; paid usage against your OpenCode account | Per-token metered billing |
| **Token handling** | Stored in `~/.config/opencode/auth.json`, refreshed automatically | You manage and rotate keys |
| **Model listing** | `scorpiox-opencode-models` from your account | Fixed by the endpoint or key |
| **Best for** | OpenCode Zen accounts wanting zero key management and free-tier access | Metered API access, custom endpoints, self-hosted servers |

Compared with other subscription providers: the Copilot provider bills against a GitHub Copilot plan, the Codex provider against a ChatGPT/Codex subscription, and the Claude Code provider against a Claude subscription. Each uses the same device-login pattern and stored-credential model described here — pick the one matching the subscription you already pay for. If you have none, the OpenCode free models are a way to work at no per-token cost. The API-key path is documented in [Using the OpenAI Provider](openai-provider.md).

---

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `error: no token found` | You have not signed in on this machine. Run `scorpiox-opencode-login`. |
| `device code expired` | The code timed out before approval. Run `scorpiox-opencode-login` again and approve promptly. |
| Credentials exist but should be replaced | Re-run with `--force` to overwrite `~/.config/opencode/auth.json`. |
| Free-tier requests are rejected | Set `OPENCODE_FREE_TIER_TOOLS=1` in your profile (see the fingerprint section above). |
| Wrong organization is used | Set `OPENCODE_ORG_ID` explicitly in your profile or environment file. |
| Usage seems unexpectedly low | Check your account and free-model quota with `scorpiox-opencode-usage`. |

---

## Related pages

- [Configuration and Profiles](scorpiox-env.md) — environment files, `/profile`, and `/use`
- [Using GitHub Copilot CLI Subscription in SCORPIOX CODE](copilot-provider.md) — the same pattern for Copilot subscriptions
- [Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE](codex-provider.md) — subscription sign-in for OpenAI services
- [Using the OpenAI Provider](openai-provider.md) — the API-key billing path