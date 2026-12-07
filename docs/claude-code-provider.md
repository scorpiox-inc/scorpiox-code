# Using Claude Code CLI Subscription in SCORPIOX CODE

Already paying for Claude Pro or Max? Then you do not need an API key at all. The **Claude Code provider** (`PROVIDER=claude_code`) lets SCORPIOX CODE ride your existing Claude subscription: you sign in once with OAuth, and every request SCORPIOX CODE makes is billed against your subscription allowance — not against a metered pay-per-token account.

This page covers the one-time OAuth login, how credentials are stored and refreshed automatically, where tokens come from, and how to run several accounts or configurations as named profiles.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** run `scorpiox-claudecode-login` once, keep `PROVIDER=claude_code`, and SCORPIOX CODE refreshes your OAuth session on its own so your Claude subscription quietly powers everything.

---

## When to use this provider

| Scenario | Why the Claude Code provider fits |
|----------|-----------------------------------|
| **You have Claude Pro or Max** | Your subscription covers usage — no per-token billing |
| **You want predictable monthly cost** | Subscription allowance instead of metered API spend |
| **You already run the Claude Code CLI** | SCORPIOX CODE reads the same credentials — one sign-in, no extra keys |
| **You want zero key management** | No API key to copy, rotate, or leak into environment variables |

If instead you hold an Anthropic console API key (or a gateway in front of a Messages-API endpoint), use `PROVIDER=anthropic` — see [the Anthropic provider page](anthropic-provider.md). For Claude models through a Google account, use `PROVIDER=google_claude`.

---

## Session login: sign in once

Login is a standard OAuth flow with PKCE, done entirely from the terminal — it works over SSH, with no browser required on the same machine:

```
scorpiox-claudecode-login
```

1. The tool prints an authorization URL.
2. Open that URL in any browser (on this machine or your laptop) and sign in to your Claude account.
3. After approving, the browser lands on a callback page showing an authorization code. Copy it.
4. Paste the code back into the terminal. The tool exchanges it for OAuth tokens and saves them.

Useful variations:

```
scorpiox-claudecode-login --force          # replace existing stored credentials
scorpiox-claudecode-login --name work      # store a second, named account
scorpiox-claudecode-login --status         # check whether you are logged in
```

When login succeeds, you can optionally let it write a ready-made `claude_code` profile at the same time (`--create-profile`), then activate it with `/profile` — see [switching profiles](#profiles-and-switching) below.

**What gets stored:** the OAuth access token, its refresh token, and the expiry time, saved to a credentials file in your home directory (`~/.claude/.credentials.json`), protected with owner-only permissions. Nothing else is written anywhere.

---

## Token persistence and automatic refresh

You log in once; SCORPIOX CODE handles expiry from there:

- **Persistence.** Your credentials stay in the credentials file across restarts. Every SCORPIOX CODE session picks them up automatically — there is no "log in again tomorrow" step.
- **Automatic refresh.** Before each request, SCORPIOX CODE checks the token's expiry. It refreshes proactively — with a five-minute safety margin — using the stored refresh token, so a request never fails mid-flight because a token expired. The refreshed tokens are written back to the credentials file, so the refresh survives restarts too.
- **Manual refresh.** If you ever want to force a fresh token (for example after an account switch), run:

```
scorpiox-claudecode-refreshtoken           # refresh only if expired
scorpiox-claudecode-refreshtoken --force   # always refresh
```

The same tokens power the companion tools, so they all work immediately after login:

```
scorpiox-claudecode-usage     # subscription usage and reset times
scorpiox-claudecode-models    # models available to your account
```

---

## Where the token comes from

By default (`CLAUDE_CODE_TOKEN_SOURCE=local`), SCORPIOX CODE reads your token from the local credentials file written by the login flow. For teams or shared machines, it can also pull the token from elsewhere without any local sign-in:

| `CLAUDE_CODE_TOKEN_SOURCE` | How the token is obtained |
|----------------------------|---------------------------|
| `local` | Read from `~/.claude/.credentials.json` (the default) |
| `http` | Fetched from an HTTP endpoint (`CLAUDE_CODE_REMOTE_URL`) |
| `ssh` | Fetched from a remote machine over SSH (`CLAUDE_CODE_SSH_HOST`, `CLAUDE_CODE_SSH_USER`) |
| `tcp` | Fetched over a raw TCP socket (`TCP_HOST:TCP_PORT`) |

This is set per profile, so a project can default to `local` for you personally while a shared machine profile uses `http` or `tcp` against a token host.

---

## Configure it

### The guided way

```
scorpiox-claudecode-login
```

Logging in and accepting the offered profile is the entire setup. The profile it writes activates the provider for you.

### The manual way

Add two lines to a `scorpiox-env.txt` file (see [Configuration and Profiles](scorpiox-env.md) for the full file cascade):

```
PROVIDER=claude_code
```

That is genuinely all that is required for a local subscription login. Optional keys:

```
# CLAUDE_CODE_TOKEN_SOURCE=local          # where the token comes from
# CLAUDE_CODE_API_URL=                    # override the Anthropic API domain
```

Inside a session, `/config` also exposes the provider and authentication settings in a grouped editor if you prefer dialogs to text files.

---

## Profiles and switching

Because a profile is just a named `scorpiox-env/<name>.txt` overlay, several Claude accounts — or Claude Code alongside API-key and other providers — coexist on one install:

- `/profile <name>` — save a switch: the chosen profile stays active across restarts.
- `/use <name>` — session-only switch: reverts when the session ends.
- `/profile` with no argument — opens the interactive picker, showing each profile's settings and a preview of what it overrides.

Typical arrangements:

```
scorpiox-env/personal.txt    PROVIDER=claude_code  (your Pro/Max subscription)
scorpiox-env/work.txt        PROVIDER=anthropic    (company API key)
scorpiox-env/router.txt      PROVIDER=scorpiox     (SCORPIOX CODE router)
```

Switch with `/profile work` for a billing-driven project, `/profile personal` for the next one. Multiple named Claude accounts are supported too — sign in again with `--name work` and point a profile at it.

---

## Claude Code subscription vs. API key

The two Anthropic paths look similar from the chat window but differ completely underneath:

| | `claude_code` (this page) | `anthropic` |
|---|---|---|
| **You authenticate with** | Claude subscription via OAuth | API key (`x-api-key`) |
| **Billing** | Your Pro/Max subscription allowance | Pay-per-token against your account |
| **Setup** | One interactive login | One key (and URL, if proxied) |
| **Maintenance** | Automatic refresh, sign in again only if the subscription changes | Rotate the key yourself |
| **Login tool** | `scorpiox-claudecode-login` | `scorpiox-anthropic-login` |
| **Best for** | Subscription holders who want predictable monthly cost | Metered access, gateways, full endpoint control |

Rule of thumb: if Anthropic bills you monthly, use `claude_code`. If Anthropic sends you an invoice per token, use `anthropic`.

---

## Quick reference

```
scorpiox-claudecode-login            # one-time OAuth login
scorpiox-claudecode-login --force    # replace stored credentials
scorpiox-claudecode-refreshtoken     # force/refresh the OAuth token
scorpiox-claudecode-usage            # check subscription usage
/profile claude                      # activate your claude_code profile
/use claude                          # session-only switch
```

```
# Minimal manual configuration
PROVIDER=claude_code
```

That is the whole surface: log in once, keep the provider set, and let SCORPIOX CODE keep the OAuth session alive while your Claude subscription does the paying.