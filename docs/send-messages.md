# Sending Messages to a Running Agent

Sometimes you want to talk to an agent that is already working: correct its course mid-generation, line up a follow-up so it runs the moment the current turn ends, or simply stop a runaway response. SCORPIOX CODE gives you four ways to do exactly that — typing in the TUI, a tilde-prefixed queue, a drop-in session inbox folder that any script or remote system can write to, and a small set of embedding API calls for host applications. All of them funnel into one submission path, so the behavior is identical no matter which door the message enters.

Docs for SCORPIOX CODE @ `656a040`.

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
- **Prefix with `~` while busy** — `~run the tests after this` queues the text instead. The transcript shows `[Queued 1] ...` to confirm, and the agent sends the queued message(s) automatically when the turn completes, marked `[Sending queued message(s)]`. You can queue several; they are joined into one delivery.
- **Press Escape while busy** — cancels the current generation outright, with `[Cancelled by user - ESC]` in the transcript. The agent stops after the current tool call finishes. Unlike an interrupt message, nothing is added to the conversation.

Because `auto` resolves to "interrupt when busy, new turn when idle", plain Enter already covers the common case; reach for `~` only when you specifically want the message to wait.

---

## The drop-in session inbox

Every session gets an inbox folder on disk:

```
.scorpiox/sessions/<id>/inbox/
```

Any process on the machine — a script, a cron job, another agent, your text editor — can deliver a message by writing a small JSON file. The agent polls the folder several times per second and submits whatever appears through the same path described above.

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
- `mode` — `auto`, `interrupt`, or `queue`. Omitted or unrecognized values behave as `auto`.

### Attaching an image

Drop an image next to the JSON file with the same name and a supported extension — `msg.png`, `msg.jpg`, `msg.jpeg`, `msg.gif`, or `msg.webp` (up to 8 MB) — and it is delivered along with the message. An image-only drop works too: `{"mode":"auto"}` with just a `msg.png` beside it.

### What happens after delivery

Consumed items are moved to `inbox/done/` — the JSON file and any image sidecar together. The `done/` folder is your delivery receipt: everything that ever reached the agent is still on disk, in order. If a dropped file is malformed or oversized, it is skipped with a warning and archived to `done/` rather than left to block the queue.

### Turn the inbox off

The inbox is enabled by default. Set `SCORPIOX_INBOX=0` in any `scorpiox-env.txt` layer (see the [configuration page](scorpiox-env.md) for how the layers stack) if you want a session that only accepts keyboard input.

---

## Remote control with SCORPIOX BOT

The session inbox is also what SCORPIOX BOT writes to when you send a message over the network, which is why the remote API behaves exactly like the local one:

```bash
curl -X POST 'http://build-box:8150/inbox?id=my-agent' \
  -H 'X-Bot-Password: <password>' \
  -H 'Content-Type: application/json' \
  -d '{"text":"run the test suite and fix any failures","mode":"auto"}'
```

`mode` takes the same three values: `queue` waits for the current turn to finish (the same thing `~` does in the TUI), `interrupt` delivers mid-generation, and `auto` lets the agent's state decide. Sending `{"text":"","mode":"interrupt"}` is the clean way to cancel a runaway generation remotely — the same path as pressing Escape, with no junk message in the transcript. The response confirms whether the agent actually picked the message up, because writing the file is not the same as delivery.

For the full remote-control surface — dashboards, watching output, fleet management — see the [SCORPIOX BOT page](scorpiox-bot.md).

---

## Embedding in your own application

If you embed SCORPIOX CODE in a host application, three public library exports cover the same ground, with no files or HTTP involved:

| Export | Behavior |
|--------|----------|
| `sx_interrupt()` | Cancels the current generation immediately — the equivalent of Escape. The agent stops after the current tool call finishes; a "done" event is emitted when cancellation completes. No-op if the agent is not busy. |
| `sx_interrupt_message(message)` | Injects a message into the running generation (between tool calls). Call while the agent is busy; repeated calls accumulate. |
| `sx_enqueue(message)` | Queues a message for after the current turn — equivalent to `~message` in the TUI. Multiple messages are bundled into one delivery. If the agent is idle it sends immediately, like a fresh turn. |

From .NET, for example:

```csharp
[DllImport("sx.dll")] static extern int sx_interrupt();
[DllImport("sx.dll")] static extern int sx_interrupt_message(string message);
[DllImport("sx.dll")] static extern int sx_enqueue(string message);
```

All three return `0` on success and `-1` if the agent is not initialized (or not busy, for `sx_interrupt_message`) — check the state before injecting.

---

## How this compares to other harnesses

Other agent harnesses have converged on the same two verbs — steer a running generation, or queue for later — but with different plumbing. OpenCode v2, for example, delivers a steer/queue pair through a durable, database-backed message queue with dedicated leader-side queue management, plus an interrupt key in its TUI. That durability survives crashes and restarts, at the cost of a database layer.

SCORPIOX CODE takes the filesystem instead. The submit path is in-memory, and the durable channel is a plain folder: a JSON file renamed atomically into `inbox/`, consumed files archived to `inbox/done/`. The practical consequences:

- **No broker, no database.** Delivery is a file rename, so any tool that can write a file — `mv`, a shell script, an HTTP gateway, a phone app via SCORPIOX BOT — is already a client.
- **An audit trail for free.** Everything delivered lives on under `inbox/done/`, which doubles as a delivery receipt.
- **A known latency floor.** The inbox is polled a few times per second, so remote drops land in well under a second — invisible for human- and bot-speed input, but not an instant-delivery guarantee.
- **Every channel is one channel.** Keyboard `~`, `POST /inbox`, and `sx_enqueue` all resolve to the same three modes, so automations behave exactly like typing.

---

## See also

- [SCORPIOX BOT: remote agent control](scorpiox-bot.md) — `POST /inbox`, dashboards, and fleet management.
- [Configuration and profiles](scorpiox-env.md) — where `SCORPIOX_INBOX` and every other setting live.