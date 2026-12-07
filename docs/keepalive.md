# Using the /keepalive Command

Provider prompt caches are fast and cheap, but they expire — usually after about five minutes of inactivity. SCORPIOX CODE's **cache keep-alive** feature solves that: it watches how long it has been since your last response, and just before the cache expires it automatically sends a tiny message (for example `keepalive, respond ok`) through the normal conversation path. Because the ping matches your conversation exactly, it lands as a cache read instead of a full re-read, and the timer resets.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** type `/keepalive` to toggle a status popup, and SCORPIOX CODE sends a one-line ping before the cache TTL runs out so your next prompt starts with a warm cache.

---

## What cache keep-alive does

When you chat with a provider, the prompt cache holds your conversation context so follow-up requests are faster and cheaper. The trade-off: an idle cache expires after roughly five minutes, and the next request pays the full price again.

Keep-alive flips this around:

- A background timer tracks the time since the last API response.
- When the idle time reaches the trigger (default 270 seconds, i.e. 4 minutes 30 seconds of a 5 minute TTL), SCORPIOX CODE sends the keep-alive message as a normal user message.
- The ping uses the same provider settings as a normal request, so the cache fingerprint matches and the response comes back as a cache read.
- Every response — your own or a ping — resets the timer.

Each ping costs a small amount of output tokens, but it keeps the whole cached context available for your next real prompt at cache-read prices.

---

## The `/keepalive` command

Run `/keepalive` with no arguments to toggle the **keep-alive popup**, a small status box you can read at a glance:

```
/keepalive
```

With arguments, `/keepalive` controls the feature:

| Command | Effect |
|---------|--------|
| `/keepalive` | Toggle the status popup |
| `/keepalive on` | Enable keep-alive (resumes it if it was paused) and show the popup |
| `/keepalive off` | Pause keep-alive and hide the popup |
| `/keepalive show` | Show the popup |
| `/keepalive hide` | Hide the popup |
| `/keepalive 45m` | Keep the cache warm for 45 minutes, then stop automatically |
| `/keepalive interval 5m` | Change the time between pings (accepts `s`, `m`, `h` units, e.g. `270s`, `5m`, `1h30m`) |
| `/keepalive message <text>` | Change the ping message (default: `keepalive, respond ok`) |
| `/goal <text>` | Shortcut for `/keepalive message <text>`; auto-enables keep-alive if it is off |
| `/goal` (no args) | Print the current goal message |

A duration argument like `/keepalive 2h` arms keep-alive for a fixed total time — SCORPIOX CODE tells you how many pings that works out to (for example, "Keep-alive for 2h (27 pings every 270s)"). If no cache exists yet, it reports that it is armed and will start after your next message creates one.

Typing `/keepalive` and pressing Tab offers completions for the subcommands and example durations: `on`, `off`, `enable`, `disable`, `show`, `hide`, `interval`, `message`, `45m`, `2h`.

`/keepalive` works even while the agent is busy — it is treated as a UI command and never interrupts the running turn.

---

## The popup UI

When shown, the popup is a small draggable box in the terminal. Grab its title bar to move it; click `[X]` (or run `/keepalive` again) to close it. It shows:

- **State** — in the title bar: `idle` (armed, waiting for the first cached response), `active` (timer running), `pinging` (a ping is being sent), or `paused` (stopped after misses or by `/keepalive off`).
- **Interval** — seconds between pings (the trigger).
- **Next ping** — countdown to the next ping while active; `sending...` while a ping is in flight.
- **Pings** — pings sent so far, against the maximum (`12 / 12` style; unlimited when no maximum is set).
- **Hits / Misses** — how many pings returned a cache read versus a cache miss. Misses are highlighted when any have occurred.
- **Max tries** — the consecutive-miss limit and the current streak.
- **Message** — the ping text currently in use.

A compact keep-alive indicator also appears on the right side of the status bar's bottom line, so you can see the state without opening the popup.

---

## Configuration keys

Keep-alive behavior is configured in `scorpiox-env.txt`. It is **disabled by default** — turn it on with `/keepalive on`, or set the master key to `1`.

| Key | Default | Description |
|-----|---------|-------------|
| `CACHE_KEEPALIVE` | `0` | Master switch. `1` enables keep-alive; `0` disables it. |
| `CACHE_KEEPALIVE_TRIGGER` | `270` | Seconds of idle time before a ping is sent. `270` = 4:30 of a 5:00 TTL, leaving a 30 second margin. |
| `CACHE_KEEPALIVE_MAX_TRIES` | `1` | Consecutive cache misses before keep-alive pauses itself (after the first miss the cache is already gone, so pinging further is pointless). |
| `CACHE_KEEPALIVE_MAX_PINGS` | `12` | Total pings before automatic stop. `0` means unlimited. `12` at a 270 s interval is about an hour of coverage. |
| `CACHE_KEEPALIVE_MESSAGE` | empty | The ping text. Empty uses the default `keepalive, respond ok`. Can also be changed at runtime with `/keepalive message` or `/goal`. |

Changes made with `/keepalive` apply to the current session; the ping state also follows your session folder (a `keepalive.json` state file keeps the session's keep-alive consistent), so restarts within the same session pick up where you left off.

For the full configuration cascade and how `scorpiox-env.txt` interacts with profiles, see [SCORPIOX CODE environment configuration](scorpiox-env.md).

---

## When to use it

- **Long thinking pauses** — you are reading a long diff or writing code and do not want the cache to lapse mid-flow.
- **Known idle windows** — starting a meeting? Run `/keepalive 2h` and your cache survives.
- **Cost-sensitive sessions** — cache reads are far cheaper than full re-reads; keeping the cache warm often saves money even after paying for the tiny pings.

When to leave it off: short, bursty sessions where every request follows the last one closely enough that the cache never expires on its own — then a ping would just add cost.

---

## Quick reference

```
/keepalive                        # toggle the status popup
/keepalive on                     # start keeping the cache warm
/keepalive off                    # pause
/keepalive 45m                    # warm the cache for 45 minutes, then stop
/keepalive interval 270s          # ping every 4m30s (default)
/keepalive message "check status" # custom ping text
/goal check status                # same as /keepalive message, auto-enables
```