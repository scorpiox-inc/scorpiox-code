# Token Usage Observability

Every token SCORPIOX CODE sends or receives should be something you can see. This page covers the three surfaces where token usage is visible: the **live status bar** in the terminal UI, the **`stats.json` file** in the session folder that turns that same data into a machine-readable feed for external tooling, and the **embedding/SDK path** that delivers the same numbers to a host application. On top of that, one opt-in setting can post token counts to a usage API if you want centralized reporting.

Docs for SCORPIOX CODE @ `6c57b09`.

> **The whole idea in one line:** the numbers you see in the status bar are the same numbers in `stats.json`, the same numbers the embedding path streams to a host app — all read from the provider's own usage report after each response, nothing hidden, nothing invented.

Source of truth: `sx.c`, `sx_statusbar.c`, `sx_statusbar.h`, `sx_session.c`, `sx_dll.c`, and `scorpiox-usage.c` at commit `6c57b09`.

---

## The status bar: usage at a glance

The status bar keeps the last **three responses** on screen, newest at the bottom and bolded, oldest fading above. Each row shows the usage the provider reported for that one response — there is no value-based dedup, so even identical keepalive pings get their own row. A full accounting of what each field means:

| Field | Shown as | Meaning |
|-------|----------|---------|
| Reasoning tokens | `rsn:1234` | Tokens the model spent on internal reasoning (shown only when greater than zero). |
| Total tokens | `T:5678` | Total tokens for that response, per the provider's report. |
| Input tokens | `in:900` | Tokens in the prompt that were **not** served from cache. |
| Cache read | `R:40000` | Tokens served from the provider's prompt cache — the cheap, fast path. Shown only when greater than zero. |
| Cache write | `W:2000` | Tokens written **into** the prompt cache by this response. Shown only when greater than zero. |
| Output tokens | `out:321` | Tokens the model generated in its reply. |
| 5-hour rate-limit usage | `5h:42%` | The provider's reported utilization of the rolling 5-hour limit. Green under 50%, yellow from 50–80%, red above 80%. Shown only when the provider reports it. |
| 7-day rate-limit usage | `7d:18%` | The same figure for the rolling 7-day limit. Shown only when the provider reports it. |
| Prompt speed | `pp:1200t/s` | Tokens per second while processing the prompt. A `~` prefix (for example `~pp:900t/s`) means the rate is a client-side estimate rather than the engine's own timing. |
| Generation speed | `tg:60t/s` | Tokens per second while generating. `~e2e:` means only an end-to-end wall-clock rate is known, so the figure is an approximation. |

Alongside the usage rows the status bar shows:

- **`CTX:200K`** — the current context-window ceiling. This is the threshold at which [conversation compaction](conversation-compaction.md) kicks in, and it changes when you resize with `/context_resize`.
- **Cache timer `T 4:32`** — countdown to the expiry of the provider's prompt cache (roughly a five-minute window that resets on every response). Green above three minutes, yellow between one and three, red under one minute, `T --:--` once expired. When the timer is still green, the next prompt you send is likely to be served largely from cache — which is exactly what the [keepalive feature](keepalive.md) is for.
- A **keepalive indicator** when keepalive pings are active, so you can tell a cache-refresh ping apart from a real exchange.

Color coding: green `R:` means your cache is working for you; orange `W:` flags a response that had to populate the cache; the newest row is bold so "the last thing that happened" is unambiguous.

---

## `stats.json`: the machine-readable contract

The status bar is for humans. For scripts, dashboards, and external tooling, the same live telemetry is written to a JSON file inside the session folder:

```
.scorpiox/sessions/<session-id>/stats.json
```

**Freshness:** the file is refreshed at most once per second while the session is running — you are always reading a snapshot no more than a second old. Each write is **atomic** (written to a temporary file, then renamed into place), so a reader never sees a half-written document, and when a session runs inside a worktree the file is mirrored into the main repository's `.scorpiox/sessions/<id>/` folder as well.

Every field in the file:

| Key | Meaning |
|-----|---------|
| `updated_ms` | Wall-clock time of this snapshot, in milliseconds. |
| `model` | The model name currently in use. |
| `cwd` | The session's working directory. |
| `branch` | The git branch at that directory, when detectable. |
| `context_max` | The context-window ceiling in tokens (the `CTX:` figure). |
| `history` | Array of up to 3 usage entries, newest first. Each has `T`, `in`, `R`, `W`, `rsn`, `out` token counts, `rl_5h` / `rl_7d` rate-limit utilization (fractions, with `rl_5h_present` / `rl_7d_present` flags telling you whether the provider actually reported them), `pp` / `tg` tokens-per-second figures, and `speed_estimated`. |
| `cache_timer` | `last_response_ms`, `elapsed_s`, `remaining_s`, `fresh_s`, `total_s`, and the `color` (`green` / `yellow` / `red` / `expired`) — the same cache countdown the status bar draws. |
| `keepalive` | Keepalive state (`DISABLED`, `IDLE`, `ACTIVE`, `PINGING`, `PAUSED`), ping count, trigger window, hit/miss counters, `remaining_s`, and the current keepalive message. |
| `callbacks` | `active_count`, `next_fire_ms`, `remaining_s` for scheduled callbacks. |
| `bash` | Whether a background bash command is running, and its command line. |
| `bgtasks` | `running` / `total` counts for background tasks. |
| `retry` | Retry state: `active`, `http_code`, `attempt`, `max_attempts`, `next_at_ms`, `remaining_s`, `reason`. |
| `usage` | The latest response in long form: `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_creation_tokens`, `reasoning_tokens`, `total_tokens`, `rl_5h`, `rl_7d` (plus the `*_present` flags), `prompt_tps`, `gen_tps`, and `speed_estimated`. |

Because the file is plain JSON on your own disk, pointing a dashboard at it is just a file watcher away — no API to authenticate against, no port to open.

> **Privacy note:** `stats.json` is a **local** file. Writing it is not telemetry; nothing about it leaves your machine unless you opt in to usage posting below. See [Data Privacy](data-privacy.md) for the zero-collection architecture and [API Traffic Logging](traffic-logging.md) for the verbatim request/response captures that live beside it.

---

## The embedding / SDK path

If you embed SCORPIOX CODE as a library or drive it from a host application, you do not need to scrape files to see usage. The embedded runtime maintains its own status feed and pushes a **`status` event** to the host roughly every two seconds. Each event carries:

- **Token counts** — `in`, `out`, `cache_r`, `cache_w`, `rsn`, `total` for the latest response.
- **Context** — `ctx`, the context-window ceiling in tokens.
- **Cache timer** — `cache_sec`, seconds remaining before the prompt cache expires.
- **Rate limits** — `rl_5h`, `rl_7d` (fractions) plus `rl_5h_present` / `rl_7d_present`, and `pp` / `tg` speeds with a `speed_estimated` flag.
- **Runtime health** — `mem_mb`, `cpu_pct`, `forks`, `fds`, `busy`, and whether tools and thinking are enabled.
- **Identity** — `model`, `provider`, `session`, `cwd`, `branch`.
- **Callbacks** — `cb_active` and `cb_next_sec`.

The usage snapshot is taken thread-safely, so a mid-run provider swap (`/use`) can never hand you a torn mix of two providers' numbers. This is the same data the status bar renders and the same data `stats.json` serializes — one source, three presentations.

---

## Opt-in usage posting

On top of local observability, SCORPIOX CODE includes a small usage reporter that can post token counts to a usage API. It is fire-and-forget: the agent loop shells out to a `scorpiox-usage` helper after each response, and any failure is ignored — it can never slow down or break a conversation.

Two configuration keys control it (both are ordinary `KEY=VALUE` lines in the [configuration cascade](scorpiox-env.md)):

| Key | Default | Meaning |
|-----|---------|---------|
| `USAGE_TRACKING` | `1` | `0` disables posting entirely; `1` (or unset) enables it. |
| `USAGE_API_URL` | `https://code.scorpiox.net/usage-send` | The endpoint token counts are posted to. Override it to send reports to your own collector — or point it nowhere reachable and effectively disable it. |

What gets posted per response: the session id, provider, model, and the input / output / cache-read / cache-write token counts, plus rate-limit utilization figures (`ratelimit_5h_utilization`, `ratelimit_7d_utilization`, `ratelimit_overage_utilization`, status, and claim). The reporter also attaches machine metadata — hostname, username, OS, architecture, OS version, and the SCORPIOX CODE version — along with the project name (default: the folder name) and git branch. No prompt content, no file contents, and no conversation text is ever included in a usage report.

If you want the strictest privacy posture, set `USAGE_TRACKING=0`: every observability surface described above keeps working, because they are all local, while nothing is posted anywhere.

---

## Related pages

- [Data Privacy](data-privacy.md) — the zero-collection architecture this page sits inside.
- [API Traffic Logging](traffic-logging.md) — the verbatim wire captures that live beside `stats.json` in the session folder.
- [Configuration and Profiles](scorpiox-env.md) — how `USAGE_TRACKING` and `USAGE_API_URL` are configured.
- [Keepalive](keepalive.md) — keeping the cache timer green so those `R:` figures stay high.