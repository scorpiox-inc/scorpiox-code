# Scheduled Callbacks and Autonomous Agent Loops

An agent is only as autonomous as its last prompt. By default, SCORPIOX CODE waits for you: the agent finishes a turn, then sits idle until the next message. Scheduled callbacks flip that model. A callback is a timer that injects a message back into the conversation after a delay, waking the agent loop again with no user intervention. The agent checks a build, polls a deploy, waits out a rate limit, or keeps a long-running task moving — and you never have to type "any update?" again.

Docs for SCORPIOX CODE @ `abaad58`.

> **The whole idea in one line:** a scheduled message arrives as if you typed it, the agent wakes up, acts, and — if you asked — schedules the next check-in.

---

## How it works

| Piece | What it does |
|---|---|
| A callback slot | One timer holding a message, a fire time, and a repeat count. Up to 8 slots can be active at once. |
| SetCallback tool | The built-in tool the agent uses to create (`set`), inspect (`list`), and remove (`cancel`) slots. |
| `/callbacks` command | Opens a popup in the TUI showing every active timer, with time remaining and repeats left. |
| Session file | Timers are stored per session on disk, so a restart does not silently drop them. |

When a timer fires, its message is delivered into the conversation exactly like a user message. The agent sees it, reasons about it, and responds. That is the entire loop: **sleep, wake, act, sleep again**.

Because the message re-enters as ordinary conversation input, the agent keeps its full context. "Check the build again in five minutes" works even an hour later — it remembers what it was building.

---

## The SetCallback tool

The agent manages timers through one tool with three actions.

### `set` — schedule a callback

| Parameter | Meaning |
|---|---|
| `delay_seconds` | How long to wait before the message is delivered. Default bounds are 1 second to 86,400 seconds (one day). |
| `message` | The text that will arrive as the user message when the timer fires (up to 2048 characters). |
| `repeat_count` | How many times to fire before the callback stops. Default 20; use `-1` for an infinite loop. |

After a repeating callback fires, it reschedules itself with the same delay, producing a steady heartbeat. The tool returns the slot ID so the callback can be cancelled precisely later.

### `list` — see what is scheduled

Shows every active slot: ID, time remaining until the next fire, and how many repeats are left. Use this to answer "what are you waiting on?" without guessing.

### `cancel` — stop a callback

Cancel a single slot by its ID, or cancel all callbacks at once. A cancelled callback never fires again.

---

## Using callbacks in practice

Just ask, in plain language:

- **Poll a long-running task:** "Check whether the CI run finished, and if it hasn't, schedule another check in 3 minutes."
- **Auto-pilot loop:** "Retry the flaky test every 10 minutes, up to 6 times, then report."
- **Wait out a limit:** "We're rate-limited until 12:00. Set a callback so you can resume when it lifts."
- **Heartbeat:** "Ping me with a status update every 15 minutes while this deploy runs." (`repeat_count: -1` style infinite heartbeats are supported; cancel when done.)
- **Deferred follow-up:** "In 30 minutes, ask me whether the staging numbers look right."

For long waits, prefer a real delay over idle spinning: a single callback with `delay_seconds: 1800` costs nothing while it waits, whereas a blocking loop burns time and context.

---

## The `/callbacks` command

In the SCORPIOX CODE TUI, type:

```text
/callbacks
```

This toggles the callback popup — a live list of every active timer for the session, showing each message, the time remaining until it fires, and the repeats left. Use it to verify a schedule was created, watch a countdown tick down, and decide whether to let a timer run or ask the agent to cancel it.

---

## Persistence and restarts

Scheduled callbacks are stored per session on disk, not just in memory. A crashed or restarted SCORPIOX CODE process does not silently lose your timers, and remote clients (such as SCORPIO BOT) can see and manage the same slots. Fire times are wall-clock, so a timer still fires at the right real-world moment even across processes and machines.

---

## Tips and limits

- **8 slots maximum** at a time; cancel finished one-shot callbacks to keep the list clean.
- **Messages are capped at 2048 characters** — keep them short and imperative ("check build #42", not a paragraph).
- **Repeat counts**: 20 by default, up to 1000, or `-1` for infinite. Always plan the stop condition, or cancel explicitly when the work is done.
- **No news is good news:** for monitoring tasks, tell the agent to stay silent unless something needs attention — a callback that fires into a conversation you must read is a notification, not a silence-by-default.
- Delays outside the allowed range are rejected with a clear error rather than silently clamped.

---

## Related pages

- [SCORPIOX BOT](scorpiox-bot.md) — remote control of SCORPIOX CODE sessions, including callback management from the bot side.
- [MCP](mcp.md) — connect external tools the agent can call while waiting between callbacks.