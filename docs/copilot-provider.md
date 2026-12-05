# Using GitHub Copilot CLI Subscription in SCORPIOX CODE

Have a GitHub Copilot subscription (Copilot Free, Pro, Pro+, Business, or Enterprise) but no desire to manage yet another API key? You can use it directly in SCORPIOX CODE. The **Copilot provider** signs you in with the same OAuth device-code login the GitHub Copilot CLI uses and runs requests against the backend your subscription already pays for. No per-token billing, no key to rotate.

This page walks through the **device-code login**, how the token is stored and kept fresh, how to switch between accounts and models, and how Copilot subscription access differs from the standard API-key provider.

Docs for SCORPIOX CODE @ `abaad58`.

---

## When to use this provider

| Scenario | Example |
|----------|---------|
| **You have a GitHub Copilot subscription** | Any paid or free Copilot plan tied to your GitHub account |
| **You don't have (or don't want) an API key** | Requests draw on your subscription's usage allowance, not metered billing |
| **Headless / over SSH / in a container** | The device-code flow works over SSH: approve in a browser on any device, no localhost redirect needed |
| **You want Claude or GPT models under one subscription** | One GitHub sign-in unlocks the models your Copilot plan includes |

If you are instead calling an OpenAI-compatible API with an API key, use the standard API-key provider instead — see [Using the OpenAI Provider](openai-provider.md). If you are on a ChatGPT or Codex subscription, see [Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE](codex-provider.md).

> **Subscription, not API.** The Copilot provider authenticates with OAuth device-code login and uses your Copilot plan's usage allowance (premium interactions). It is a different billing model from an API key.

---

## Step 1 — Sign in with the device-code flow

Run the dedicated login command:

```bash
scorpiox-copilot-login
```

This uses GitHub's **OAuth device-code flow**, which is deliberately headless-friendly. SCORPIOX CODE prints a link and a one-time code:

```
┌─────────────────────────────────────────────────────┐
│  Visit: https://github.com/login/device             │
│  Enter code: XXXX-XXXX                              │
└─────────────────────────────────────────────────────┘
```

Do exactly what it asks:

1. **Open the URL** (`https://github.com/login/device`) in a browser on any device — including your phone.
2. **Sign in to GitHub** and enter the one-time device code.
3. **Authorize** the requested permissions.

SCORPIOX CODE polls GitHub in the background and completes automatically the moment you approve. There is no localhost redirect and no URL pasting. Device codes are time-limited (typically under 15 minutes) — if the code expires before you authorize, just run the command again.

Useful options:

| Option | Effect |
|--------|--------|
| `scorpiox-copilot-login --force` | Overwrite existing stored credentials |
| `scorpiox-copilot-login --name <account>` | Save this login as a named account (see [Multiple accounts](#multiple-accounts)) |

On success, SCORPIOX CODE writes your credentials to `~/.copilot/.credentials.json` and configures a profile automatically.

---

## Step 2 — Use the provider

Select the provider with a single setting:

```
PROVIDER=copilot
```

Or from the command line:

```bash
scorpiox --provider copilot
```

The default model is chosen for your plan (for example `claude-sonnet-5`); override it with `COPILOT_MODEL=<model>` if you want a specific model your plan includes. To see what your account can access, run `scorpiox-copilot-models`, which lists the models your Copilot plan exposes.

To check your allowance and plan, run `scorpiox-copilot-usage` — it reports your premium interaction quota, how much remains, and your reset date.

---

## How the token is stored and refreshed

Two layers of tokens are involved, and SCORPIOX CODE manages both:

1. **Your GitHub token** is saved to `~/.copilot/.credentials.json` after the device-code login.
2. A **short-lived Copilot session token** is exchanged from it automatically when needed, and cached in `~/.copilot/.copilot-token-cache.json`.

You will never be asked to re-enter the exchange manually:

- On startup, SCORPIOX CODE loads the cached session token and re-exchanges it **only when it has expired**.
- During a session, a `401 Unauthorized` response triggers one automatic refresh and a retry, so long conversations survive token expiry.
- You can force it with `scorpiox-copilot-refreshtoken --force`.

Because the long-lived token lives on disk under your home directory, the setup survives restarts and new terminal sessions — log in once.

### Environment token overrides

If you prefer to supply a GitHub token from the environment (for example in CI), the Copilot provider checks, in order:

1. `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, or `GITHUB_TOKEN` environment variables
2. The local credential files under `~/.copilot/` and `~/.config/github-copilot/`

### Remote token sources

For fleets and shared machines, `COPILOT_TOKEN_SOURCE` can fetch credentials from somewhere other than the local disk:

| `COPILOT_TOKEN_SOURCE` | Where the token comes from |
|------------------------|----------------------------|
| `local` (default) | Files under your home directory |
| `ssh` | A remote machine (`COPILOT_SSH_HOST`, `COPILOT_SSH_USER`, optional `COPILOT_SSH_PORT`, `COPILOT_SSH_PASS`) |
| `tcp` | A TCP endpoint |
| `remote` | An HTTP endpoint (`COPILOT_REMOTE_URL`) |

You can also point at a specific credentials file with `COPILOT_CREDENTIALS_FILE`.

---

## Multiple accounts

Sign in more than once with `--name` to keep several GitHub accounts side by side:

```bash
scorpiox-copilot-login --name work
scorpiox-copilot-login --name personal
```

Each named login is saved under `~/.copilot/accounts/<account>.json` and gets its own profile (for example `copilot_work`), so you can jump between employers, orgs, or a work/personal split without re-authenticating.

---

## Switching profiles: `/profile` vs `/use`

SCORPIOX CODE profiles are named sets of settings. Two commands switch between them:

| Command | Behavior |
|---------|----------|
| `/profile <name>` | Switches the **saved** configuration to that profile — the choice persists into future sessions. `/profile` with no argument opens a picker. |
| `/use <name>` | Switches to a profile **for this session only** — no file is written, and the next session returns to the saved profile. |

Typical Copilot flows:

- You logged in as `copilot` and later added a second account `copilot_work`. Use `/use copilot_work` to try the work account for one session without changing your default.
- The work account should be the default from now on: `/profile copilot_work`.

See [Configuration and Profiles](scorpiox-env.md) for the full resolution rules and where profile files live.

---

## Copilot subscription vs. the API-key provider

The two paths look similar in configuration but are different billing models:

| | Copilot provider (`PROVIDER=copilot`) | OpenAI provider with API key |
|---|---|---|
| **Authentication** | OAuth device-code login, one sign-in | An API key such as `OPENAI_API_KEY` |
| **Billing** | Your Copilot plan's usage allowance (premium interactions) | Per-token metered billing |
| **Token handling** | Stored and refreshed automatically by SCORPIOX CODE | You manage the key |
| **Best for** | Copilot subscribers who want zero key management | Pay-per-token access, custom endpoints, self-hosted OpenAI-compatible servers |

If you have a GitHub Copilot subscription, this provider is almost always the simpler option — you sign in once and forget about it. Reach for the API-key provider only when you specifically need metered API access or a custom endpoint. The full API-key path is documented in [Using the OpenAI Provider](openai-provider.md).

---

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| `device code expired — please try again` | The code timed out before you approved. Run `scorpiox-copilot-login` again and authorize promptly. |
| `authorization was denied by the user` | The sign-in was rejected in the browser — run the login again and approve the permissions. |
| Requests fail with authentication errors after a while | Force a refresh: `scorpiox-copilot-refreshtoken --force`. SCORPIOX CODE also retries automatically once on `401`. |
| Wrong account is being used | Check which profile is active with `/profile`; re-run login with `--name` to add another account. |
| Usage seems unexpectedly low | Check premium interaction quota and reset date with `scorpiox-copilot-usage`. |

---

## Related pages

- [Configuration and Profiles](scorpiox-env.md) — environment files, `/profile`, and `/use`
- [Using the OpenAI Provider](openai-provider.md) — the API-key billing path
- [Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE](codex-provider.md) — subscription sign-in for OpenAI services