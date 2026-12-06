# API Traffic Logging and Complete Remote Call Transparency

The one thing that separates a tool you can trust from a tool you have to believe is this: can you see every byte that left your machine?

Most AI coding agents make a cloud API call behind your back and only show you the answer. The prompt you wrote, the files the agent decided to attach, the tool schema it advertised, the endpoint, the model's token count — all of it is invisible. You get a reply and you are expected to take on faith that nothing else went up with it.

SCORPIOX CODE does the opposite. **Every request it sends to a remote model endpoint, and every response it gets back, is written to disk on your machine, verbatim, into the session's `traffic/` folder.** There is no sampling, no "only the last N," and no opt-in flag you have to find. If it went over the wire, there is a file for it.

Docs for SCORPIOX CODE @ `6c57b09`.

> **The whole idea in one line:** every outgoing request and incoming response is saved verbatim under `.scorpiox/sessions/<session>/traffic/` — your prompt, the endpoint, the headers, the payload, the timestamps, the token usage — as plain files you can open, grep, and prove with.

Source of truth: `sx_session.c`, `sx_provider.h`, the per-provider capture code, and `scorpiox-traffic` at commit `6c57b09`.

---

## Zero black-box network activity

Here is the most honest possible proof of transparency: **you can reconstruct any turn by opening a folder.**

No dashboard is summarizing what was sent. No opaque telemetry blob. The proof is a directory of plain files on your disk, right next to the conversation transcript. If you want to know exactly what SCORPIOX CODE sent to the model at turn 42, you open `raw/042-req-body.json` and read it. That is the entire trust model: **inspectable, filesystem-native, and append-only by design.**

| | SCORPIOX CODE | Typical AI coding agents |
|---|---|---|
| Can you see the exact request body sent | **Yes** — `raw/*-req-body.json` | No |
| Can you see the exact response received | **Yes** — `raw/*-res-body.json` / `raw/*-resp-<status>.json` | No |
| Endpoint URL and headers recorded | **Yes** — `raw/*-req-headers.txt` | Rarely |
| Token usage per call persisted | **Yes** — `raw_usage/*-usage.json` | Sometimes, in memory only |
| Running timeline of every call | **Yes** — `traffic.log` | No |
| Where the record lives | **Your disk only** | Their servers, if anywhere |
| Can you replay a call | **Yes** — from the saved body + URL | No |

---

## Where it lives

Everything lives inside the session folder you already own, next to the transcript:

```
.scorpiox/sessions/<session-id>/
    traffic/
        traffic.log
        raw/
        raw_messages/
        raw_usage/
```

The `traffic/` directory is created when the session starts, so it is always present even if the session never makes a single model call. There is no central store, no cloud copy, and no background upload of this directory. It is plain text and JSON that you own outright — the same ownership guarantee as the rest of the session folder (see the privacy page).

Header files are written with restrictive file permissions (`0600`), so the audit trail is yours and yours alone on a shared box.

> **A note on fallbacks.** In standalone provider runs where there is no active session directory, captures fall back to a timestamped directory under `.scorpiox/traffics/`. There is also an optional in-memory capture mode: setting `SX_DRAM_TRAFFIC_MB` gives you a bounded RAM ring that flushes to disk on exit (or early, on error). Inside an interactive session — the normal case — everything lands in the session `traffic/` directory shown above.

---

## What gets captured, per call

Every model round-trip is a **request** followed by a **response**, and each is broken down into its raw pieces. Files are numbered by a per-session sequence (`001`, `002`, `003`, ...) so the order of calls is unambiguous and pairs up cleanly.

| File | What it holds |
|------|---------------|
| `traffic.log` | The running timeline: one line per call with timestamp, sequence number, provider name, HTTP status, and byte count. The index you scan first. |
| `raw/NNN-req-headers.txt` | The request line — method, endpoint URL — plus every header sent, including content type, model, and user agent. |
| `raw/NNN-req-body.json` | The exact JSON body sent: system prompt, full conversation, tool definitions, tool calls, and context. This is the data that left your machine. |
| `raw/NNN-res-body.json` / `raw/NNN-resp-<status>.json` | The exact response payload received, verbatim — including the model's full reply and any error bodies. |
| `raw_messages/` | A convenience copy of request/response bodies for OpenAI-compatible providers, for tools that want one file per direction. |
| `raw_usage/NNN-usage.json` | The provider's own usage object for that call — input, output, cache read/write token counts. A per-call ledger. |

If a request fails to serialize, the failed body is still saved, marked `INVALID-req-body.json`, rather than silently dropped. Nothing vanishes.

### Credentials are masked, everything else is verbatim

The capture is complete on *content* — your prompt, your code, your context, the model's reply — but it is deliberately careful on *credentials*. Secret-bearing header lines are masked on disk, so you can read the request without holding a live key in plaintext:

```
x-api-key: ***REDACTED***
Authorization: Bearer [REDACTED]
```

Every other header — content type, model, user agent, rate-limit headers — is recorded exactly as sent. You get the full forensic picture of *what* was sent to *where*, without the audit trail itself becoming a place where a live secret sits on disk. The body is never redacted: that is your own prompt and context, and it is the whole point of the transparency guarantee.

### Worktree dual-write

If you run SCORPIOX CODE inside a git worktree, every capture is written twice — into the worktree session and into the matching session folder under the main repository — so the audit trail stays complete no matter which checkout you inspect.

---

## Why this exists

Three reasons, all of them about you having the receipts:

1. **Auditability.** You can verify, byte for byte, that the agent sent what you think it sent and received what you think it received. If a model behaved unexpectedly, the exact request that produced the behavior is on disk. No "trust me, it only sent the prompt."

2. **Replay and debugging.** The saved request body plus the endpoint URL is everything you need to reproduce a call outside the agent. Point a `curl` at the same URL with the same body and you have the identical request — for triage, for a bug report to a provider, or for an A/B test of a prompt.

3. **Token and cost forensics.** `raw_usage/` gives you a per-call token ledger, and `traffic.log` gives you the timestamps. Together they show, per session, exactly where tokens went and when — input, output, and how much came back from the provider's cache. The same numbers power the [status bar and `stats.json`](usage-observability.md).

Because the trail is filesystem-native, it survives the session. You can read it, you can delete it, and there is no server copy to ask us to wipe, because there never was one.

---

## `scorpiox-traffic`: capture anything, not just the agent

The per-session `traffic/` directory covers every model call SCORPIOX CODE makes. For a broader net, there is a standalone capture tool, `scorpiox-traffic`, that wraps *any* command and records its HTTP/HTTPS traffic through a local proxy. It writes to `.scorpiox/traffics/<capture-id>/` with a `traffic.log`, a `raw/` tree, the generated CA certificates it used, and replay material.

```
scorpiox-traffic <command> [args...]
```

Examples:

```
scorpiox-traffic curl https://api.example.com/v1/chat
scorpiox-traffic my-script.sh --verbose
scorpiox-traffic --clear    # delete all captures under .scorpiox/traffics/
```

Use it when you want to see what a *separate* tool is sending over the network, not just the agent's own model calls. The agent's built-in logging (the `traffic/` directory above) is always on and needs no wrapper; `scorpiox-traffic` is the opt-in tool for arbitrary processes.

---

## Inspecting a session

A few patterns that come up a lot:

**How many model calls did this session make, and how big were they?**
```
wc -l .scorpiox/sessions/<id>/traffic/traffic.log
tail .scorpiox/sessions/<id>/traffic/traffic.log
```
Each line is one call: timestamp, sequence number, HTTP status, byte count.

**What did the agent send on call 7?**
```
less .scorpiox/sessions/<id>/traffic/raw/007-req-body.json
```

**Where did it go, and did it hit a rate limit?**
```
grep -E "429|403|5[0-9][0-9]" .scorpiox/sessions/<id>/traffic/traffic.log
less .scorpiox/sessions/<id>/traffic/raw/007-req-headers.txt
```

**What came back?**
```
less .scorpiox/sessions/<id>/traffic/raw/007-res-body.json
```

**Token usage per call:**
```
ls .scorpiox/sessions/<id>/traffic/raw_usage/
cat .scorpiox/sessions/<id>/traffic/raw_usage/007-usage.json 2>/dev/null
```

Everything is plain text and JSON, so `jq`, `grep`, `diff`, and `less` all work on it the way they work on anything else in your repo. The record is also useful to the agent itself: when a session is compacted or resumed, the continuation instructions point at `traffic/` so context that lived only in past HTTP calls is not lost.

---

## How this fits the privacy story

The traffic record is the *positive* half of the privacy guarantee. The negative half — no telemetry, no phone-home, data stays on your disk — is on the privacy page. Together they say the same thing from two directions:

- **Nothing leaves except what you pointed at a model**, and that is what you configured.
- **And whatever does leave is recorded locally, verbatim, so you can prove it.**