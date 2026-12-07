# Scheduled Callbacks and Autonomous Agent Loops

An agent normally waits for you. You type, it replies, it waits again. But some tasks do not fit that rhythm: a build that takes forty minutes, a deploy you want checked every five, a queue you want polled until it drains. Forcing a human to keep typing "any update yet?" turns the agent into a chat widget with extra steps.

SCORPIOX CODE solves this with **scheduled callbacks**: timers that send a message back into the conversation after a delay. When a timer fires, its message re-enters the conversation exactly as if you had typed it — which re-awakens the agent loop and gets it working again, with no user intervention.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** the agent sets a timer with the `SetCallback` tool; when the timer fires, a pre-written message is injected into the session as a user message, waking the agent up to do the next step — or to check in with you.

---

## Why callbacks matter

Autonomous work needs three things: a way to wait, a way to wake up, and a way to survive across that wait. Callbacks provide all three:

- **Auto-pilot chains.** The agent finishes step one, schedules a callback ("continue with step two"), and goes idle. The timer wakes it, and it continues without you watching the clock.
- **Polling.** Waiting for a CI run, a log file, or a queue to drain? Schedule a callback for 60 seconds from now that says "check the build status again." Each firing re-checks, until the answer arrives or the repeat count runs out.
- **Long-running work.** A task that legitimately takes longer than one turn should not hold the conversation open. The agent schedules a callback for the expected duration and reports back when it fires.

Because the timer fires as a user message, every callback the agent sets is visible in the transcript: you always see what woke it up and why.

---

## The SetCallback tool

The agent manages timers through the built-in `SetCallback` tool. You do not need to call it yourself — ask the agent to "check back in five minutes" or "watch the deploy and tell me when it settles" — but knowing the three actions helps you steer it.

### Actions

| Action | What it does |
|--------|--------------|
| `set` | Schedules a new timer (or reuses a free slot). |
| `list` | Shows every active timer: its slot ID, the message it will send, time remaining, and repeats left. |
| `cancel` | Cancels one timer by callback ID — or all timers at once if no ID is given. |

### The parameters of `set`

| Parameter | Meaning |
|-----------|---------|
| `delay_seconds` | How long to wait before the message fires. Bounds are configurable via `CALLBACK_DELAY_MIN` / `CALLBACK_DELAY_MAX` (defaults: 1 second to 24 hours). |
| `message` | The text injected into the conversation when the timer fires. It arrives as a user message, so write it as an instruction to the agent ("poll the build status") or as a check-in to you ("the nightly run finished"). |
| `repeat_count` | How many times the timer fires before it retires itself. The default is 20; `-1` means infinite, and each firing re-schedules with the same delay. This is what turns a one-shot reminder into a poller. |

A few practical details:

- **Eight timer slots** are available at once, so the agent can run several independent polls or check-ins side by side.
- **Repeats are cheap.** An infinite callback simply re-arms itself after each fire, so a 300-second infinite callback is a five-minute heartbeat that costs nothing to maintain.
- **Cancelling is exact.** Cancel by callback ID to retire one poller and leave the others running; cancel all to reset the schedule completely.
- **Timers are absolute, not relative.** Each slot records a wall-clock fire time, so a repeating callback keeps its original cadence and a restarted session can reason about what is still owed.

### What a scheduled callback looks like in practice

You might say: *"Watch the release pipeline and tell me when it goes green, check every two minutes."* The agent then sets an infinite (or long) callback with a two-minute delay whose message is "check the pipeline status now." Every two minutes that message arrives, the agent checks, stays silent if there is nothing to report, and speaks up the moment the pipeline turns green — or when you cancel it.

---

## The /callbacks command

To see what is ticking, type:

```
/callbacks
```

This opens the **active callbacks popup**: a list of every scheduled timer with its slot ID, the message it will deliver, time remaining, and repeats left. From the popup you can:

- **Verify the agent's plan.** If the agent scheduled a poll you did not expect, you can see it and cancel it before it fires.
- **Cancel a specific timer** by selecting it, or clear everything at once.
- **Confirm nothing is left running.** When autonomous work finishes, a quick `/callbacks` tells you the schedule is empty.

The popup is available in the interactive terminal UI; remote clients (such as SCORPIOX BOT) manage the same timers through their own interfaces, because the schedule is stored per-session and shared by all clients.

---

## Callbacks and long sessions

Two habits make callbacks dependable:

1. **Prefer repeating timers for waiting.** A single "wake me in 600 seconds" callback dies after one shot. A repeating one keeps the heartbeat alive until the condition you are waiting for is met — and you can stop it any time with `/callbacks`.
2. **Cancel when done.** When a monitored task completes, cancel the poller (by ID, if several are running). An idle infinite callback keeps injecting its message and keeps the agent waking up for nothing.

Used this way, callbacks turn SCORPIOX CODE from a chat loop into an agent that can genuinely run for hours: it sets its own alarms, does the next thing, checks again, and only speaks when you need to hear from it.
