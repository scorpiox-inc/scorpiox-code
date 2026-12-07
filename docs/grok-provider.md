# Using Grok Build Subscription in SCORPIOX CODE

Already paying for xAI's Grok Build subscription? Then you do not need an API key at all. The **Grok provider** (`PROVIDER=grok`) lets SCORPIOX CODE ride your Grok subscription through the official xAI CLI OAuth session: you sign in once with the `grok` CLI's device-auth login, and SCORPIOX CODE picks up the stored session, refreshes it automatically, and bills usage against your subscription allowance instead of a metered pay-per-token account.

This page covers the one-time session login, how credentials are stored and refreshed, where tokens come from, how to check your subscription usage, and how to run several accounts or setups as named profiles.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** run `grok login --device-auth` once, run `scorpiox-grok-login` to wire up the `grok` profile, and SCORPIOX CODE keeps your OAuth session fresh on its own so your Grok Build subscription quietly powers everything.

---

## When to use this provider

| Scenario | Why the Grok provider fits |
|----------|-----------------------------|
| **You have a Grok Build subscription** | Your subscription covers usage — no per-token billing |
| **You already run the xAI `grok` CLI** | SCORPIOX CODE reads the same stored session — one sign-in, no extra keys |
| **You want zero key management** | No API key to copy, rotate, or leak into environment variables |
| **You want predictable subscription cost** | Weekly/monthly credit allowances instead of metered API spend |

If instead you hold an xAI API key (`XAI_API_KEY`, `api.x.ai`), that is the metered pay-per-token path — see the contrast below.

---

## Subscription login vs. API-key usage

These two paths look similar but are billed and authenticated differently:

| | Grok provider (`PROVIDER=grok`) | Standard API-key usage |
|---|---|---|
| **Authentication** | OAuth session from the official `grok` CLI login (device auth) | A raw API key in an environment variable |
| **Endpoint** | xAI's subscription endpoint (`cli-chat-proxy.grok.com`) | The developer API (`api.x.ai`) |
| **Billing** | Your Grok Build subscription allowance | Pay-per-token against your API credit |
| **Login step** | Sign in once in a browser; session persists | None — just set the key |
| **Expiry handling** | Automatic token refresh, five-minute safety margin | Not applicable |
| **Usage check** | `scorpiox-grok-usage` shows subscription credit used | Billing console only |

The Grok provider works even if a bare `XAI_API_KEY` is set in the environment: it is only used as a fallback when no stored login session exists. With a real login session in place, your subscription is what powers requests.

---

## Session login: sign in once

Login goes through xAI's official CLI. Run the helper:

```
scorpiox-grok-login
```

What it does:

1. **Looks for the `grok` CLI** (on your PATH, or in the usual install locations). If it is installed, the helper launches `grok login --device-auth` for you — a standard device-auth flow: a short code is shown, you approve it in your browser at xAI, and the CLI stores your session in `~/.grok/auth.json`.
2. **Creates a ready-to-use `grok` profile** at `~/.claude/scorpiox-env/grok.txt` (if you do not already have one), containing just the essentials:

   ```
   PROVIDER=grok
   MODEL=grok-4.6
   GROK_MODEL=grok-4.6
   GROK_TOKEN_SOURCE=local
   ```

3. **Reports where your credentials live**, so you can verify the file exists.

If the `grok` CLI is not installed yet, the helper tells you how to install it and, as an alternative, how to copy an existing `~/.grok/auth.json` from another machine:

```
scp ~/.grok/auth.json user@host:~/.grok/auth.json
```

Useful variations:

```
scorpiox-grok-login --profile-only   # just write the grok profile, skip launching login
scorpiox-grok-login --status         # JSON summary: is the CLI installed, are you logged in, does a profile exist
```

---

## Token persistence and automatic refresh

You sign in once; SCORPIOX CODE handles expiry from there:

- **Persistence.** Your session lives in the credentials file (`~/.grok/auth.json` by default). Every SCORPIOX CODE session picks it up automatically — there is no "log in again tomorrow" step.
- **Automatic refresh.** Before each request, SCORPIOX CODE checks the stored token's expiry. When it is within five minutes of expiring, it performs an OAuth refresh — discovering xAI's token endpoint, exchanging the stored refresh token, and writing the new access token and refresh token back to the credentials file — so a request never fails mid-flight because a token expired. Refresh survives restarts too.
- **Automatic recovery.** If a request nonetheless comes back unauthenticated, SCORPIOX CODE refreshes the token and retries the request once, so you rarely need to intervene.
- **Manual refresh.** After an account switch or other odd state, you can force a fresh token from the terminal:

  ```
  scorpiox-grok-refreshtoken          # refresh if the stored token is expired
  scorpiox-grok-refreshtoken --force  # always refresh
  ```

**Where tokens come from.** By default (`GROK_TOKEN_SOURCE=local`) the stored login file is read directly. You can also point SCORPIOX CODE elsewhere — see the next section — and as a last resort a plain `XAI_API_KEY` environment variable is used if no stored session exists.

---

## Configuration reference

Everything is a `KEY=VALUE` line in a `scorpiox-env.txt` file (or profile). See [SCORPIOX CODE environment and profiles](scorpiox-env.md) for how files stack.

| Key | Meaning |
|-----|---------|
| `PROVIDER=grok` | Activates the Grok provider. |
| `GROK_TOKEN_SOURCE` | Where the token comes from: `local` (default; `~/.grok/auth.json`), `http` (fetch from `GROK_REMOTE_URL`), `ssh` (fetch via `GROK_SSH_HOST`/`GROK_SSH_PORT`/`GROK_SSH_USER`/`GROK_SSH_PASS`), or `tcp` (raw socket). |
| `GROK_MODEL` | Model ID to use; default `grok-4.6`. `grok-4.5` is the lighter option. Short names also work: `opus`/`sonnet` map to grok-4.6, `haiku` maps to grok-4.5. |
| `GROK_CREDENTIALS_FILE` | Override the credentials file path (useful for non-standard setups). |
| `GROK_REMOTE_URL` / `GROK_SSH_*` | Connection details for the `http` and `ssh` token sources. |

Two handy companions:

```
scorpiox-grok-usage           # subscription credit usage: weekly/monthly limit % used, reset times
scorpiox-grok-usage --json    # raw billing data
scorpiox-grok-models          # list the model IDs your account can use
```

---

## Profiles and switching

The login helper creates a profile named `grok`. Switch to it in a session with either:

- **`/profile grok`** — saved switch. Written to disk, stays active after restarts. This is the one you want for daily use.
- **`/use grok`** — session-only switch. Nothing is written; your next session returns to your saved profile. Ideal for a quick experiment.

Turn either off with `/profile off` or `/use off`. A profile is just a delta file, so you can keep several Grok setups side by side — for example a second credentials file via `GROK_CREDENTIALS_FILE`, or a pinned model — and switch between them instantly. When you switch, the cached OAuth token is discarded and reloaded for the new profile, so account switches take effect immediately.

---

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| "Failed to load Grok OAuth token" | Run `scorpiox-grok-refreshtoken --force`, or sign in again with `grok login --device-auth`. Verify the credentials file exists (`scorpiox-grok-login --status` tells you where). |
| Requests unexpectedly billed per token | You may be falling back to `XAI_API_KEY` because no stored session exists. Check `~/.grok/auth.json` is present and `GROK_TOKEN_SOURCE=local`. |
| Usage seems wrong | Run `scorpiox-grok-usage` to see weekly/monthly credit usage and reset times directly from your subscription. |
| Logged into the wrong account | Sign out and back in with `grok login --device-auth`, then `scorpiox-grok-refreshtoken --force`. |

---

## See also

- [SCORPIOX CODE environment and profiles](scorpiox-env.md) — how `scorpiox-env.txt` files stack, and `/profile` vs `/use`
- [Claude Code provider](claude-code-provider.md) — the same subscription-riding model for Claude Pro/Max
- [Anthropic provider](anthropic-provider.md) — direct API-key usage, for contrast