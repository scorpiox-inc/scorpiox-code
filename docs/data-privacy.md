# Privacy Architecture and Zero Data Collection Guarantee

SCORPIOX CODE ships no privacy policy. It ships an architecture that makes the policy a non-issue.

There is no account to create, no server that knows you exist, and no background process that phones home. The reason we can guarantee **zero data collection and zero telemetry** is not that we promise to delete what we collect. It is that there is no collection mechanism to delete. Your prompts, your code, and your tool output go exactly one place you point them — the model endpoint in your config — and everything else (sessions, logs, history) is a plain folder on your disk that you own outright.

This page explains what that guarantee means in practice, where your data actually lives, and how to verify the whole thing yourself.

Docs for SCORPIOX CODE @ `b978da9`.

---

## The one-line proof

We **literally do not know how many active users we have.**

Most AI coding tools — OpenCode, Cursor, and most others in this category — track every single user. They phone home on launch, count active installations, and report usage back to a central server. That means they can tell you "1.2 million users this month."

SCORPIOX CODE cannot do that. It has **no phone-home mechanism, no telemetry pings, and no user registration.** There is no backend that receives a "hello, I'm running" from your machine, so there is no dashboard counting heads. If we can't count you, we can't track you. That is not a marketing claim — it is an architectural constraint: the code simply has no channel to report.

> **Why does this matter to you?** Because the tools that count their users have, by design, a pipe from your machine to their servers. SCORPIOX CODE does not open that pipe. What is not sent cannot be logged, aggregated, or leaked.

---

## What "zero data collection" actually means

Three things that come standard in a commercial tool are absent from SCORPIOX CODE by construction, not by configuration:

1. **No phone-home.** There is no background heartbeat, no periodic check-in, and no "is this user still alive" ping. If you run SCORPIOX CODE with the network cable unplugged, it does the same thing it does online (against a local endpoint) — it never notices the difference.
2. **No telemetry pings.** There is no metrics endpoint, no crash-reporting service, and no anonymous usage counter. The binary has nowhere to send a number, so it never sends one.
3. **No user registration.** You do not sign up. There is no login, no email, no license activation, and no identity tied to your machine. The binary runs because you have it on disk, full stop.

None of these are settings you can flip off. There is nothing to flip — the code path does not exist. That distinction matters: a setting you can disable can be silently re-enabled, a default can drift, a checkbox can be reworded in a terms update. A capability that is not present cannot be switched on later without shipping new code you can inspect.

---

## Where your data lives: 100% local filesystem ownership

Everything SCORPIOX CODE records for a session lives in a directory under your local filesystem:

```
.scorpiox/sessions/<session-id>/
```

Within it you will find the conversation history, per-message event files, status dumps, and (only when you explicitly turn on traffic capture) the raw HTTP request/response pairs. These files are:

- **Written to your disk, not to a server.** They are local artifacts, not uploads.
- **Yours to inspect.** Open them, diff them, or grep them — they are plain files.
- **Yours to delete.** Removing `.scorpiox/sessions/<id>/` removes that session's record entirely.

There is no shadow copy, no "synced to the cloud," no backup we hold. If you wipe the directory, the data is gone.

```bash
# List your local sessions
ls .scorpiox/sessions/

# Inspect one session's conversation
cat .scorpiox/sessions/<session-id>/conversation.json

# Delete a session entirely (local-only, irreversible)
rm -rf .scorpiox/sessions/<session-id>
```

Because there is no server-side copy, "data deletion" is trivial and total: delete the directory. See [Long-Horizon Agent Tasks: Conversation Compaction and Filesystem Session Architecture](conversation-compaction.md) for the full anatomy of a session folder.

---

## You own the network: direct endpoint control

The **only** outbound network connections SCORPIOX CODE makes are to the LLM endpoints you explicitly configure. No default endpoint is baked in to "just work" with a hosted service.

That means you decide, completely, where requests go:

- **Local inference on your machine** — point it at a llama.cpp or vLLM server running on `localhost`.
- **Inference on your LAN** — a dedicated GPU box, an internal vLLM cluster, a private SGLang deployment.
- **A cloud provider you chose** — an OpenAI, Anthropic, or other API key you supply, hitting an endpoint you named.

Nothing else leaves. There is no secondary "telemetry" host, no update-check beacon, no usage-reporting service riding along in the background. The network surface of the tool is exactly the endpoints you wrote into your config.

---

## The one opt-in switch (off by default)

For full transparency, here is the *only* place a session-event network call is possible: the session event telemetry feature, gated by the `EMIT_SESSION_TRACKING` setting.

- **Default: `0` (disabled).** Out of the box, this feature does nothing and sends nothing.
- **Enabled: `1`.** Only when you set it to `1` does it send session event data to `EMIT_SESSION_API_URL` (a URL you control).

This is the inverse of how most tools behave. Their telemetry is on by default and buried in the terms of service; this one is off by default and requires an explicit setting to turn on. If you never set it, there is no such network traffic.

```ini
# Default (shipped) — telemetry off, nothing sent
EMIT_SESSION_TRACKING=0
```

When enabled, the data sent is machine metadata (hostname, OS, architecture, version) plus the session events you are already writing to disk. You choose the destination. You choose whether it exists at all.

---

## Verify it yourself

You do not have to take this on faith. A few things you can check on your own machine:

1. **Watch the network.** Run SCORPIOX CODE with a packet capture (e.g. `tcpdump` or `Wireshark`) and confirm the only outbound connections are to the endpoint you configured.
2. **Look at the disk.** Confirm sessions appear under `.scorpiox/sessions/` and nowhere else.
3. **Confirm the default.** The config default for `EMIT_SESSION_TRACKING` is `0`. If you have not set it, no session telemetry is active.
4. **Run air-gapped.** Point it at a local inference server, disconnect from the internet entirely, and use it. It works, because it was never designed to need anything else.

If any of those steps surprise you — an unexpected host, a file outside your filesystem — that would be a bug worth reporting, not expected behavior.

---

## The bottom line

- **No account, no phone-home, no telemetry pings** — we genuinely cannot count our active users.
- **All session data stays on your local filesystem** (`.scorpiox/sessions/`) and is yours to inspect or delete.
- **The only network calls are to the LLM endpoints you configure** — local, LAN, or a provider you choose.
- **The one optional telemetry switch is off by default** and must be explicitly enabled.

You can run SCORPIOX CODE fully air-gapped, against your own inference, and it will behave exactly as it does on the open internet — because it was built to have nothing to send in the first place.
