# Using OpenAI Codex & ChatGPT Subscription in SCORPIOX CODE

Have a ChatGPT subscription (Plus, Pro, Business, or Enterprise) that includes OpenAI Codex, but no desire to manage an API key and pay per token? You can use it directly in SCORPIOX CODE. The **Codex provider** signs you in with the same OAuth device-code login the official Codex CLI uses, then runs requests against the ChatGPT backend your subscription already covers. No API key, no metered billing.

This page walks through the **device-code login**, how the token is stored and refreshed automatically, how to keep several accounts side by side and switch between them, and how Codex subscription access differs from the standard API-key provider.

Docs for SCORPIOX CODE @ `656a040`.

---

## When to use this provider

| Scenario | Example |
|----------|---------|
| **You have a ChatGPT subscription with Codex** | Any plan that includes Codex usage limits |
| **You don't want an API key** | Requests draw on your subscription's allowance, not per-token billing |
| **Headless / over SSH / in a container** | The device-code flow works anywhere: approve in a browser on any device, no localhost redirect needed |
| **You want the models your plan exposes** | One sign-in unlocks the Codex models available to your account |

If you are instead calling an OpenAI-compatible API with an API key, use the standard API-key provider — see [Using the OpenAI Provider](openai-provider.md). If you are on a GitHub Copilot subscription, see [Using GitHub Copilot CLI Subscription in SCORPIOX CODE](copilot-provider.md).

> **Subscription, not API.** The Codex provider authenticates with OAuth device-code login and uses your ChatGPT plan's usage limits. It is a different billing model from an API key.

---

## Step 1 — Sign in with the device-code flow

Run the login command:

```bash
scorpiox-codex-login
```

This uses OpenAI's **OAuth device-code flow**, which is deliberately headless-friendly. SCORPIOX CODE prints a link and a one-time code:

```
Follow these steps to sign in with ChatGPT:

1. Open this link in your browser and sign in to your account
   https://auth.openai.com/codex/device

2. Enter this one-time code (expires in 15 minutes)
   XXXX-XXXX

Waiting for authorization
```

Do exactly what it asks:

1. **Open the URL** (`https://auth.openai.com/codex/device`) in a browser on any device — including your phone.
2. **Sign in to OpenAI** and enter the one-time device code.
3. **Authorize** the requested permissions.

SCORPIOX CODE polls OpenAI in the background and completes automatically the moment you approve. There is no localhost redirect and no URL pasting. Device codes expire after 15 minutes — if the code expires before you authorize, just run the command again. Device codes are a common phishing target: never share the code with anyone.

Useful options:

| Option | Effect |
|--------|--------|
| `scorpiox-codex-login --force` | Overwrite existing stored credentials |
| `scorpiox-codex-login --name <account>` | Save this login as a named account (see [Multiple accounts](#multiple-accounts)) |
| `scorpiox-codex-login --browser` | Fall back to browser login with a localhost callback, if your account does not have device-code login enabled |
| `scorpiox-codex-login --status` | Show whether you are logged in, and when the token expires — without printing any tokens |

On success, SCORPIOX CODE writes your credentials to `~/.codex/auth.json` (with owner-only file permissions) and offers to create a `codex` config profile automatically.

---

## Step 2 — Use the provider

After the profile is created, switch to it from chat:

```
/profile codex
```

Or set `PROVIDER=codex` in your configuration. Either way, requests now go through the ChatGPT backend with your subscription. The default model is `gpt-5.6-terra`; override it with `MODEL=<model>` if you want a different model your plan includes. To see what your account can access, run `scorpiox-codex-models`, which lists the models your Codex account exposes. To check how much of your allowance you have used, run `scorpiox-codex-usage`.

You can also tune reasoning depth for supported models with `CODEX_REASONING_EFFORT` (`low`, `medium`, `high`, `max`, or `off`).

---

## How the token is stored and refreshed

Two tokens are involved, and SCORPIOX CODE manages both for you:

1. **Your access token** is saved to `~/.codex/auth.json` after the device-code login, alongside a long-lived **refresh token**.
2. When the access token nears expiry, SCORPIOX CODE refreshes it automatically in the background using the refresh token, and updates the saved file.

You will never be asked to re-authenticate for routine expiry:

- Before each request, SCORPIOX CODE checks the token's expiry and refreshes it ahead of time when needed.
- If a request comes back unauthorized, SCORPIOX CODE performs one automatic refresh and retries, so long conversations survive token rotation.
- You can force a refresh at any time with `scorpiox-codex-refreshtoken --force`.

Because the long-lived token lives on disk under your home directory, the setup survives restarts and new terminal sessions — log in once.

### Inspecting your token

You never need to read the token by hand, but if you want to confirm what is stored:

```bash
scorpiox-codex-fetchtoken -local    # JSON with your tokens, read from ~/.codex/auth.json
scorpiox-config --verbose           # shows the config cascade in effect
scorpiox-config --get CODEX_TOKEN_SOURCE
```

`scorpiox-codex-login --status` reports your login state and token expiry without ever printing the token itself.

### Remote token sources

For fleets and shared machines, `CODEX_TOKEN_SOURCE` can fetch credentials from somewhere other than the local disk:

| `CODEX_TOKEN_SOURCE` | Where the token comes from |
|----------------------|----------------------------|
| `local` (default) | `~/.codex/auth.json` |
| `ssh` | A remote machine (`CODEX_SSH_HOST`, `CODEX_SSH_USER`, optional `CODEX_SSH_PORT`, `CODEX_SSH_PASS`) |
| `tcp` | A TCP endpoint |
| `remote` | An HTTP endpoint (`CODEX_REMOTE_URL`) |

You can also point at a specific credentials file with `CODEX_CREDENTIALS_FILE`.

---

## Multiple accounts

Sign in more than once with `--name` to keep several ChatGPT accounts side by side:

```bash
scorpiox-codex-login --name work
scorpiox-codex-login --name personal
```

Each named login is saved under `~/.codex/accounts/<account>.json` and gets its own profile (for example `codex_work`), so you can jump between employers, orgs, or a work/personal split without re-authenticating.

---

## Switching profiles: `/profile` vs `/use`

SCORPIOX CODE profiles are named sets of settings. Two commands switch between them:

| Command | Behavior |
|---------|----------|
| `/profile <name>` | Switches the **saved** configuration to that profile — the choice persists into future sessions. `/profile` with no argument opens a picker. |
| `/use <name>` | Switches to a profile **for this session only** — nothing is written to disk, and the next session returns to your saved profile. |

Typical Codex flows:

- You logged in as `codex` and later added a second account `codex_work`. Use `/use codex_work` to try the work account for one session without changing your default.
- The work account should be the default from now on: `/profile codex_work`.

See [Configuration and Profiles](scorpiox-env.md) for the full resolution rules and where profile files live.

---

## Codex subscription vs. the API-key provider

The two paths look similar in configuration but are different billing models:

| | Codex provider (`PROVIDER=codex`) | OpenAI provider with API key |
|---|---|---|
| **Authentication** | OAuth device-code login, one sign-in | An API key such as `OPENAI_API_KEY` |
| **Billing** | Your ChatGPT plan's usage limits | Per-token metered billing |
| **Token handling** | Stored, checked, and refreshed automatically by SCORPIOX CODE | You manage the key |
| **Models** | The Codex models your plan exposes | Anything your API account can access |
| **Best for** | ChatGPT subscribers who want zero key management | Pay-per-token access, custom endpoints, self-hosted OpenAI-compatible servers |

If you have a ChatGPT subscription with Codex, this provider is almost always the simpler option — you sign in once and forget about it. Reach for the API-key provider only when you specifically need metered API access or a custom endpoint. The full API-key path is documented in [Using the OpenAI Provider](openai-provider.md).

---

## Troubleshooting

| Symptom | What to try |
|---------|-------------|
| `device code login is not enabled for this Codex server` | Run `scorpiox-codex-login --browser` to sign in with the browser callback flow instead |
| Code expired before you approved | Run `scorpiox-codex-login` again to get a fresh code |
| `credentials already exist` | Run `scorpiox-codex-login --force` to replace the stored login |
| Requests keep failing after login | Run `scorpiox-codex-refreshtoken --force`, then `scorpiox-codex-usage` to confirm the account is reachable |
| Not sure which account is active | `scorpiox-codex-login --status` shows identity and expiry without printing tokens |