# Sending Messages to a Running Agent

Sometimes you want to talk to an agent that is already working: correct course mid-generation, line up a follow-up so it runs the moment the current turn ends, or simply stop a runaway response. SCORPIOX CODE gives you four ways to do exactly that — typing in the TUI, a tilde-prefixed queue, a drop-in session inbox folder that any script or remote system can write to, and a small set of embedding API calls for host applications. All of them funnel into one submission path, so the behavior is identical no matter which door the message enters.

Docs for SCORPIOX CODE @ `85b11ac`.

> **The whole idea in one line:** every message goes through one submit path with three delivery modes — `auto`, `interrupt`, and `queue` — and you can reach that path from the keyboard, a JSON file dropped on disk, an HTTP POST, or an API call.

---

## The three submit modes

| Mode | What happens | Use it when |
|------|--------------|-------------|
| `auto` | The agent decides from its current state: if it is idle your message starts a new turn; if it is busy, the message is delivered as an interrupt. | The default. You just want the message to arrive, however the agent happens to be. |
| `interrupt` | The message cuts into the current generation: it is delivered between tool calls, and the agent picks it up on the fly. Multiple interrupts accumulate and are delivered together. | You need to change direction *now* — "stop, use the staging config instead". |
| `queue` | The message waits. It is held, and sent automatically the moment the agent finishes its current turn. Queued messages are combined into a single delivery. | You have a follow-up you do not want to interrupt for — "after that, also run the tests". |

Two special prefixes work in every mode, from every channel: a message starting with `/` is treated as a slash command, and one starting with `!` runs as a shell command when the agent is idle.

---

## In the terminal (TUI)

At the keyboard, the mode is decided by two things: whether the agent is busy, and whether you typed a tilde.

- **Press Enter while idle** — starts a new turn, as always.
- **Press Enter while busy** — your message is delivered as an interrupt: it appears in the transcript as `[Interrupt] ...` and the agent folds it into its current work between tool calls.
- **Prefix with `~` while busy** — `~run the tests after this` queues the text instead. The input line shows `[Queued 1] ...` to confirm, and the agent sends the queued message(s) automatically when the turn completes, marked `[Sending queued message(s)]`. You can queue several; they are joined into one delivery.
- **Press Escape while busy** — cancels the current generation outright, with `[Cancelled by user - ESC]` in the transcript. Unlike an interrupt message, nothing is added to the conversation.

Because `auto` resolves to "interrupt when busy, new turn when idle", plain Enter already covers the common case; reach for `~` only when you specifically want the message to wait.

---

## The drop-in session inbox

Every session gets an inbox folder on disk:

```
.scorpiox/sessions/<id>/inbox/
```

Any process on the machine — a script, a cron job, another agent, your text editor — can deliver a message by writing a small JSON file. The agent polls the folder (with a sub-second latency) and submits whatever appears through the same path described above.

### The handshake: write, then rename

Write your message to a `.tmp` file first, then rename it into place. This is the atomic-publish handshake, and it guarantees the agent never sees a half-written file:

```bash
SESSION=.scorpiox/sessions/my-agent
cat > "$SESSION/inbox/msg.json.tmp" <<'JSON'
{ "text": "use the staging config, not production", "mode": "interrupt" }
JSON
mv "$SESSION/inbox/msg.json.tmp" "$SESSION/inbox/msg.json"
```

The JSON file has two fields:

- `text` — the message (the key `content` works as an alias).
- `mode` — `auto`, `interrupt`, or `queue`. Omitted or unrecognized means `auto`.

Rules of the folder:

- The file must be named `<stem>.json`; the stem may contain letters, digits, `_`, `-`, and `.` (no path separators, no `..`).
- Stems are processed in sorted order, so `01.json`, `02.json`, ... gives you deterministic ordering.
- A JSON file must be 64 KB or smaller; oversized or malformed files are skipped and archived.
- Once consumed, the JSON (and any image) is moved to `inbox/done/` — you always have an audit trail of what was delivered.

### Attaching an image

Drop an image next to the JSON, using the same stem and one of the extensions `png`, `jpg`, `jpeg`, `gif`, or `webp`:

```
.scorpiox/sessions/my-agent/inbox/msg.json      <- the text
.scorpiox/sessions/my-agent/inbox/msg.png       <- optional sidecar, same stem
```

Images up to 8 MB are attached to the message automatically. An image-only message (no `text`) is also fine — it arrives as `[image]`.

### Turn the inbox off

The inbox is enabled by default. Set `SCORPIOX_INBOX=0` in any `scorpiox-env.txt` layer (see the [configuration page](scorpiox-env.md) for how the layers stack) if you want a session that only accepts keyboard input. An empty inbox folder is a no-op either way.

---

## Remote control with SCORPIOX BOT

The session inbox is also what SCORPIOX BOT writes to when you send a message over the network, which is why the remote API behaves exactly like the local one:

```bash
curl -X POST 'http://build-box:8150/inbox?id=my-agent' \
  -H 'X-Bot-Password: <password>' \
  -H 'Content-Type: application/json' \
  -d '{"text":"run the test suite and fix any failures","mode":"auto"}'
```

`mode` takes the same three values. A `queue` message is delivered after the current turn (the same thing `~` does in the TUI); `interrupt` delivers mid-generation; `auto` lets the agent's state decide. Sending `{"text":"","mode":"interrupt"}` is the clean way to cancel a runaway generation remotely — the same path as pressing Escape, with no junk message in the transcript. The response confirms whether the agent actually picked the message up, because writing the file is not the same as delivery.

For the full remote-control surface — dashboards, watching output, fleet management — see the [SCORPIOX BOT page](scorpiox-bot.md).

---

## Embedding in your own application

If you embed SCORPIOX CODE in a host application, three public library exports cover the same ground, with no files or HTTP involved:

| Export | Behavior |
|--------|----------|
| `sx_interrupt()` | Cancels the current generation immediately — the equivalent of Escape. |
| `sx_interrupt_message(message)` | Injects a message into the running generation (between tool calls). Call while the agent is busy; repeated calls accumulate. |
| `sx_enqueue(message)` | Queues a message for after the current turn; if the agent is idle it sends immediately, like a fresh turn. |

From .NET, for example:

```csharp
[DllImport("sx.dll")] static extern int sx_interrupt();
[DllImport("sx.dll")] static extern int sx_interrupt_message(string message);
[DllImport("sx.dll")] static extern int sx_enqueue(string message);
```

All three return `0` on success. `sx_interrupt_message` and `sx_enqueue` return `-1` if the agent is not busy (or the buffers are full), so check the state before injecting.

---

## How this compares to other harnesses

Other agent harnesses have converged on the same two verbs — steer a running generation, or queue for later — but with different plumbing. OpenCode v2, for example, delivers a steer/queue pair through a durable, database-backed message queue with dedicated queue-management handling, plus an interrupt key in its TUI. That durability survives crashes and restarts, at the cost of a database layer.

SCORPIOX CODE takes the filesystem instead. The submit path is in-memory, and the durable channel is a plain folder: a JSON file renamed atomically into `inbox/`, consumed files archived to `inbox/done/`. The practical consequences:

- **No broker, no database.** Delivery is a file rename, so any tool that can write a file — `mv`, a shell script, an HTTP gateway, a phone app via SCORPIOX BOT — is already a client.
- **An audit trail for free.** Everything delivered lives on under `inbox/done/`, which doubles as a delivery receipt.
- **A known latency floor.** The inbox is polled a few times per second, so remote drops land in well under a second — invisible for human- and bot-speed input, but not an instant-delivery guarantee.
- **Every channel is one channel.** Keyboard `~`, `POST /inbox`, and `sx_enqueue` all resolve to the same three modes, so automations behave exactly like typing.

---

## See also

- [SCORPIOX BOT: remote agent control](scorpiox-bot.md) — `POST /inbox`, dashboards, and fleet management.
- [Scheduled callbacks](callbacks.md) — timers that re-awaken the agent from inside the session.
- [Configuration and profiles](scorpiox-env.md) — where `SCORPIOX_INBOX` and every other setting live.