# Privacy Architecture and Zero Data Collection Guarantee

SCORPIOX CODE is built on a single privacy principle: your machine keeps your data, full stop. There is no phone-home mechanism, no telemetry pings, no analytics pipeline, and no user registration. This page explains what that means in practice, why it is architecturally guaranteed rather than a policy promise, and how you can verify it yourself.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** SCORPIOX CODE has no mechanism to send data anywhere about you — so the ultimate proof is that we literally do not know how many active users we have.

---

## The ultimate proof: we cannot count you

Every tool that collects usage data knows exactly how many people use it. SCORPIOX CODE does not, and that is the honest answer to the question "how private is this really?"

Tools such as OpenCode, Cursor, and most commercial AI assistants know their active-user counts, because every install quietly reports home. SCORPIOX CODE has no equivalent channel:

- **No telemetry pings.** There is no background request that says "I am running" or "I used feature X."
- **No user registration.** You never create an account, never activate a license with a server, and never hand over an email address to use the tool.
- **No usage analytics.** Prompts, tool calls, and results are not uploaded, aggregated, or profiled — not even under an "anonymous" identifier.
- **No crash beacons.** If something fails, the details stay in local logs you can read.

The consequence is plain: **SCORPIOX cannot tell whether one person or one hundred thousand people use SCORPIOX CODE.** Other tools 100% track their users and know their active counts; we are structurally incapable of the same. This is not a promise we made and could break — it is a guarantee enforced by the absence of any mechanism that could break it.

---

## 100% local filesystem ownership

Everything SCORPIOX CODE produces about a session lives on your disk, under `.scorpiox/sessions/` in your project tree:

| What | Where it lives |
|------|----------------|
| Conversation history and session state | `.scorpiox/sessions/<session id>/` |
| Tool executions (commands, file edits, fetches) | Session folder, written as they happen |
| Hooks and lifecycle logs | `.scorpiox/sessions/<session id>/hooks.log` |
| Network request/response traces | `.scorpiox/sessions/<session id>/traffic/` |
| Live statistics | `.scorpiox/sessions/<session id>/stats.json` |

Nothing in that table leaves your machine on its own. If you want to audit what a session did — today, or six months from now — you open the folder and read it. There is no server-side copy to subpoena, and no retention policy to negotiate, because there is no server-side anything.

This also means your data outlives no one: your session history is as private and as portable as any other file you own, and it stays available after any future change to SCORPIOX CODE.

---

## Direct network control

SCORPIOX CODE makes exactly one kind of network call: the requests you ask it to make. When you send a prompt, the text goes to the model endpoint you configured — and nowhere else.

- **Local inference first-class.** Point SCORPIOX CODE at llama.cpp, vLLM, or any engine serving an OpenAI-compatible API on your LAN, and prompts never touch the internet at all.
- **You choose the endpoint.** Cloud providers are used only when you explicitly configure them, with your own credentials, to your own chosen destination.
- **No second recipient.** SCORPIOX sits between you and the endpoint you picked; it does not add a relay, a mirror, or a shadow copy of your traffic.

You can verify this at two levels: every remote exchange is written byte-for-byte to your session's `traffic/` folder (see [API Traffic Logging](traffic-logging.md)), and any firewall or network monitor on your machine will show nothing but the endpoint(s) you configured.

---

## The one opt-in channel: session event tracking

Because the default is "nothing leaves," there is one deliberately designed exception. SCORPIOX CODE ships an opt-in session event channel, controlled by the `EMIT_SESSION_TRACKING` setting:

- **Off by default.** Out of the box, tracking is disabled and no event is ever sent.
- **Explicitly on, explicitly addressed.** If you enable it, you also control the destination URL, so you decide where (if anywhere) events go — for example, to your own self-hosted collector.
- **Never a backdoor.** The channel is visible in plain text configuration, documented here, and behaves like every other network setting: you own it.

For a zero-collection footprint, simply leave the default in place. There is nothing to configure and nothing to opt out of.

---

## Verifying the guarantee yourself

Do not take this page's word for it:

1. **Run with no outbound access.** Disconnect the machine or block it at the firewall; SCORPIOX CODE runs normally against a local engine.
2. **Watch the wire.** Point a network monitor at SCORPIOX CODE and you will see only the endpoint(s) you configured — no analytics hostnames appear anywhere.
3. **Read the session folder.** After any session, inspect `.scorpiox/sessions/` and confirm that everything it recorded is there and nothing is missing from it.
4. **Check the configuration.** Open your `scorpiox-env.txt` (see [Configuration and Profiles](scorpiox-env.md)) and confirm `EMIT_SESSION_TRACKING=0` or absent — that is the shipped default.

---

## Related pages

- [Privacy Policy & Data Architecture](privacy.md) — what each SCORPIOX product collects, and the SCORPIO+ tiers for SCORPIOX BOT.
- [API Traffic Logging](traffic-logging.md) — the byte-for-byte record of every remote call, on your own disk.
- [Configuration and Profiles](scorpiox-env.md) — how every setting, including the opt-in tracking channel, is written as plain `KEY=VALUE` lines.
- [Usage Observability](usage-observability.md) — how you can observe your own usage locally without anyone else observing you.