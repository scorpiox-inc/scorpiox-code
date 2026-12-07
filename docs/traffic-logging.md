# API Traffic Logging and Complete Remote Call Transparency

Every time SCORPIOX CODE talks to a remote LLM provider, it writes the entire exchange to your own disk — the exact request it sent, the exact response it received, the headers, the timestamps, and the token usage. Nothing happens over the network that you cannot afterwards read, byte for byte, from a folder in your project tree.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** every outgoing HTTP request and every incoming response is saved verbatim to `.scorpiox/sessions/<session>/traffic/`, giving you an immutable, filesystem-native audit trail of exactly what left your machine on every turn.

---

## Why transparency matters

Remote LLM calls are the one part of an agent you cannot see by watching the terminal. If you are accountable for what your tooling sends — for compliance, for debugging a misbehaving model, for auditing what context reached a provider — a black box is not acceptable. SCORPIOX CODE's answer is that the network is never the system of record: **your filesystem is**.

Concretely, for every request SCORPIOX CODE makes to any remote provider, you get:

- **The exact data sent** — the full request body JSON: prompts, system context, tool definitions, tool call results.
- **The exact endpoint and headers** — URL, method, and request headers, so you can verify where the call went.
- **The exact response** — status, headers, and the complete response payload as received.
- **Timestamps and usage** — when each call happened and how many tokens it consumed.

There is zero black-box network activity: if something went out, it is in your `traffic/` folder.

---

## Where the logs live

All traffic for one session lives under that session's folder:

```
.scorpiox/sessions/<session>/
├── conversation.json      # full conversation history
├── traffic/               # the audit trail (this page)
│   ├── traffic.log        # one-line summary per request/response
│   ├── raw/               # verbatim request/response captures
│   ├── raw_messages/      # request/response bodies, ready to replay
│   └── raw_usage/         # token-usage objects per request
├── trace.jsonl            # data-flow trace
└── events.jsonl           # structured event log
```

The session folder is created per TUI session, so audit trails never mix between sessions. When a session is compacted or resumed, the traffic folder follows the session — captures continue under the same session's `traffic/` directory rather than leaking into a stale one.

### Inside `traffic/`

| File or folder | What it contains |
|----------------|------------------|
| `traffic.log` | An append-only summary: one timestamped line per request and per response, e.g. `[14:23:05] #003 POST /v1/messages -> 200 (8123 bytes)`. Read it first to index what happened and when. |
| `raw/` | The verbatim captures. `NNN-req-headers.txt` and `NNN-req-body.json` hold the request; `NNN-res-headers.txt` and `NNN-res-body.json` hold the response. The number is the request sequence (`001`, `002`, ...), so every exchange lines up by index. |
| `raw_messages/` | The request and response bodies alone (`NNN-req.json`, `NNN-res.json`) — the clean payloads, without header noise, ready to open, diff, or feed to another tool. |
| `raw_usage/` | `NNN-usage.json` per request: the usage object the provider returned, so token counts per turn are queryable without parsing full responses. |

One safety note: `authorization` headers are stripped before headers are written to the log. Your credentials never end up in the audit trail; everything else about the call does.

---

## Inspecting a session's traffic

Because the trail is plain files, ordinary tools are all you need.

**What happened during the session:**

```bash
cat .scorpiox/sessions/<session>/traffic/traffic.log
```

**What exactly was sent on turn 3:**

```bash
cat .scorpiox/sessions/<session>/traffic/raw/003-req-body.json | jq .
```

**What came back, and what it cost:**

```bash
cat .scorpiox/sessions/<session>/traffic/raw/003-res-body.json | jq .
cat .scorpiox/sessions/<session>/traffic/raw_usage/003-usage.json
```

**Did anything unexpected leave the machine?** Compare the endpoints in `raw/003-req-headers.txt` (or the URLs recorded in `traffic.log`) against the providers you expect. The files are the answer — no telemetry, no external service required.

Captures are plain JSON on disk, so you can also point `jq`, `grep`, your editor, or a log pipeline at them directly. This is what makes the trail auditable rather than merely available.

---

## Capturing third-party CLI traffic: `scorpiox-traffic`

The same transparency principle extends beyond SCORPIOX CODE's own providers. `scorpiox-traffic` wraps any CLI command in a local capture proxy and records everything it sends over HTTP/HTTPS:

```bash
scorpiox-traffic curl https://api.example.com/v1/models
scorpiox-traffic claude -p 'hi'
```

Output lands in `.scorpiox/traffics/<session-id>/` with multiple formats for easy analysis:

| Output | Contents |
|--------|----------|
| `raw/` | Verbatim request and response captures |
| `curl/` | Ready-to-run `curl` commands that replay each captured call |
| `conversation.jsonl` | The exchanges as JSON Lines |
| `summary.json` / `all.har` | Aggregate summary and a standard HAR archive for browser-based analysis |

Use `scorpiox-traffic --clear` to delete all captures under `.scorpiox/traffics`, and `scorpiox-traffic --help` for the full option list.

---

## Zero-disk mode: `SX_DRAM_TRAFFIC_MB`

On memory-constrained or ephemeral setups, traffic capture can run entirely in RAM. Set a MiB budget:

```bash
SX_DRAM_TRAFFIC_MB=32 scorpiox
```

How the ring behaves:

- Captures are buffered in a fixed-size in-memory FIFO. When the budget is full, the oldest captures are evicted — the newest turns are always kept.
- `SX_DRAM_DUMP_ON_ERROR=1` (the default) flushes whatever is in the ring to disk if the session errors, so a failure always leaves evidence behind.
- `SX_DRAM_TRAFFIC_MB=0` disables DRAM-mode traffic capture (default in DRAM mode).
- In normal (non-DRAM) operation, captures go straight to the session's `traffic/` folder as described above — no configuration needed.

The `/dram` command shows live ring statistics: entry count, used vs. cap, and bytes evicted.

---

## How this fits the rest of the audit story

Traffic logging is one layer of a per-session trail. Alongside `traffic/`, each session folder keeps `conversation.json` (what was discussed), `trace.jsonl` (how data flowed through the pipeline), and `events.jsonl` (structured events). When a session is compacted or resumed, SCORPIOX CODE points the assistant at the previous session's folder — including its `traffic/` directory — so continuity of context never costs you continuity of the audit trail.

For the configuration cascade and profile system that governs these settings, see [Configuration and Profiles](scorpiox-env.md). For the provider-specific login flows that produce the credentials excluded from these logs, see the provider pages in this documentation set.