# Remote Agent Control and Fleet Management with SCORPIOX BOT

You are running SCORPIOX CODE agents on a build box, a home server, or a cluster of machines — and you want to drive them from your phone or a laptop in another room. The terminal you SSH into is not built for that. SCORPIOX BOT is: a self-hosted supervisor that turns any machine running SCORPIOX CODE into a controllable node, with a headless HTTP API for automation and scripts, and a live web dashboard for humans.

Both tiers are written in pure C, ship as single native executables, and have zero cloud dependencies: **`scorpiox-bot-api`** is the headless backend (one executable per route, served by `scorpiox-server`), and **`scorpiox-bot-web`** is the browser UI (also one executable per route, proxying to the API). The `scorpiox-bot` binary in SCORPIOX CODE supervises both under one process, discovers them automatically, and can even tunnel out to a mesh hub so no inbound port is ever opened.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** run `scorpiox-bot` on any box, and every SCORPIOX CODE session on that machine becomes a REST addressable, streamable, keyboardable endpoint — list sessions, dispatch prompts, watch the terminal in real time, kill and respawn — from a browser dashboard, a script, an iOS app, or another AI agent, across as many nodes as you register.

---

## The mental model: a node is a box, a session is a pane

Three concepts cover the entire system:

- **Node** — one machine running the bot daemons, exposing its API on a port (default `8150`). Your laptop, the build server, a workstation in another office. Nodes are declared in a small JSON registry; the dashboard and API work against "the local node" or "that node" identically.
- **Session** — a live SCORPIOX CODE agent running in a terminal multiplexer pane on that node. Sessions are identified by name; their conversation, telemetry, and IPC files live in the session's own folder, and the bot API reads and writes those same files.
- **The API is the product** — the web dashboard is just one client of the same HTTP surface. Anything the dashboard does, a `curl` call can do too. Every route also answers `?format=json`, so AI automation never has to parse HTML.

```
browser / script / phone app
        |
        v
  scorpiox-bot-web  (:8155)   -- HTML dashboard + proxy wrappers, ?node=<id> selects the node
        |
        v
  scorpiox-bot-api  (:8150)   -- stateless HTTP routes over session files
        |
        v
  SCORPIOX CODE sessions      -- tmux/multiplexer panes, .scorpiox/sessions/<id>/ state
```

---

## Start SCORPIOX BOT

One command starts both tiers on the local machine:

```bash
scorpiox-bot                    # API on :8150, web dashboard on :8155
scorpiox-bot -P 'a-long-secret' # set the node password (or export BOT_PASSWORD)
scorpiox-bot -p 9000            # custom web dashboard port
scorpiox-bot --api-port 8150    # custom API port
scorpiox-bot --api-only         # headless: API only, no dashboard
scorpiox-bot --web-only         # dashboard only (proxying elsewhere)
scorpiox-bot status             # are both daemons responding?
scorpiox-bot init-nodes         # write an editable nodes template
```

The supervisor auto-discovers the bot-api and bot-web executables plus `scorpiox-server` beside itself, injects the environment they need, and keeps the children tied to its own lifecycle — on Linux and macOS they die with the supervisor even on a hard kill, and on Windows a Job Object does the same. Nothing is left orphaned.

`scorpiox-bot init-nodes` emits a starter registry you can edit:

```json
{
  "nodes": [
    { "id": "local", "name": "Local Machine", "url": "http://127.0.0.1:8150",
      "relay": false, "relay_mode": "auto" },
    { "id": "remote-box-1", "name": "Remote Machine", "url": "http://YOUR-OTHER-MACHINE-IP:8150",
      "relay": false, "relay_mode": "auto" }
  ]
}
```

Each node is just an id, a display name, and a URL. Point `url` at any box running an API and it joins your fleet; the registry is plain files on disk (`BOT_NODE_FILES`), so there is no database and no account required.

---

## Authentication

There are two mutually compatible modes, decided by whether the node has a password:

**Node password (the self-hosted default).** Set with `-P` or `$BOT_PASSWORD`. Clients present it in any of three ways, checked in this order:

- `Authorization: Bearer <password>` header — the pattern mobile and script clients use.
- `X-Bot-Password: <password>` header.
- `?pwd=<password>` query parameter — convenient for browser links, but headers are cleaner because query strings end up in logs.

Every request without a match gets `401`; a valid token but missing permission gets `403` on cloud deployments.

**Scorpio+ JWT (cloud-hosted deployments).** When the node sits behind the standard auth service, it accepts the same JWT cookie/bearer token used across the platform, with a `bot` (or `admin`) permission claim gating access.

Because browser `EventSource` connections cannot carry custom headers, there is a ticket exchange for streaming URLs: `POST /auth_ticket` mints a short-lived (30 second) signed ticket from your password, and you pass `?ticket=<val>` to SSE endpoints instead of the password itself. Tickets are single-use and cannot be chained — you cannot mint a new ticket from an existing one — so a leaked stream URL stops working almost immediately.

---

## The headless API

All routes are plain HTTP served by `scorpiox-server` from the bot-api directory. A representative set:

| Route | Method | What it does |
|---|---|---|
| `/sessions` | GET | Live sessions joined with their session folders: name, model, provider, start time, working directory, attachment state. Supports `?id=<name>` for one session and `?all=1` to include historical folders. |
| `/sessions` | POST | Spawn a session for a project name (`my-app`) or a directory path (`~/work`, `D:\src\x`), optionally with a session `name` or an env `profile`. |
| `/sessions` | DELETE | Kill a session by id. |
| `/terminals` | POST | Start a plain terminal session with no agent — a shell, or any command you name. |
| `/inbox` | POST | Deliver a message to a running session, with delivery semantics (see below). |
| `/stream` | GET | Server-Sent Events terminal output: raw ANSI pane frames, roughly 12 FPS while changing, near zero CPU while idle. |
| `/peek` | GET | One-shot render of a session's pane as JSON, raw text, or a PNG image (~5 ms, in-process renderer). |
| `/peek_sse` | GET | Live raster PNG stream of the pane — the "watch this terminal" primitive for lightweight clients. |
| `/conversation` | GET | The session's conversation as JSON, with `?after=<n>` slicing for incremental polling. |
| `/text_stream_sse` | GET | Token-by-token generation stream, pushed at roughly 50 ms cadence — the cheapest way to watch an agent "think". |
| `/stats` | GET | Token usage, cache countdown, branch, working directory. |
| `/callbacks`, `/keepalive` | GET/POST | Read and remotely control the session's scheduled follow-ups and cache keep-alive. |
| `/queue` | GET/POST/PUT/DELETE | The Quick Message queue: drop text files into a project's queue folder for later pickup. |
| `/session_title`, `/resume`, `/commands`, `/thinking` | GET/POST | Human-readable titles, remote `/resume` of past sessions, the agent's command list, and a live "is it working?" presence flag. |

### Dispatching a prompt

The reliable way to talk to a running session is `POST /inbox`:

```bash
curl -X POST 'http://build-box:8150/inbox?id=my-agent' \
  -H 'X-Bot-Password: <password>' \
  -H 'Content-Type: application/json' \
  -d '{"text":"run the test suite and fix any failures","mode":"auto"}'
```

This is not "write to a pipe and hope". The message is written atomically into the session's inbox — a temporary file renamed into place — which is the exact same submission path the on-screen keyboard uses, so a busy agent sees it through its normal queueing rules. The modes map to what you would expect: `auto` behaves like typing at the keyboard, `queue` waits for the agent to finish its current turn (prefixed with `~`), and `interrupt` cancels the current generation. The response then confirms whether the agent actually picked the message up — writing the file is not delivery, and the API says so.

There is also `POST /send?id=<session>` for raw keystroke-style sends when you want to emulate typing literally.

### Watching output

Three observation levels, pick by budget:

- **`/conversation?id=<id>&after=<n>`** — poll the transcript incrementally. Cheapest, no persistent connection, perfect for scripts and CI.
- **`/text_stream_sse?id=<id>`** — subscribe to the token stream. You get the reply as it is generated, one delta at a time.
- **`/stream?id=<id>`** or **`/peek_sse?id=<id>`** — full terminal emulation over SSE: ANSI frames or pre-rendered PNGs. Use these when you need to see slash-command UI, progress bars, or anything that is not plain chat text.

All of them are ordinary HTTP; any SSE-capable client works, including `curl -N`.

---

## The web dashboard

Open `http://<box>:8155/` and you get the fleet hub, rendered entirely server-side in C — the first paint has no network wait:

- **Fleet overview** — every registered node with live session counts; click through to any node's sessions.
- **Session cards** — spawn, kill, and open sessions; new sessions can target a project folder, a profile, or a plain terminal.
- **Chat view** (`/chat?id=<session>`) — a full conversation UI with live streaming, a draggable telemetry infobox (tokens, cache countdown, elapsed thinking time), statusbar, and peek modals.
- **Terminal view** (`/terminal?id=<session>`) — an edge-to-edge fullscreen terminal with live streaming, window-resize synchronization, and raw keystroke routing back to the session.
- **Screen observer** (`/screen?id=<session>`) — a read-only live view built on the PNG raster stream; ideal for projecting a wall of agents.
- **Quick Messages** — the `/queue` UI: create, edit, and delete queued instructions on any node.
- **Browser (Machineless)** — launch a SCORPIOX CODE session inside an ephemeral Linux VM that runs in your own browser tab, with no node, server VM, or container involved.
- **Node management** — add servers, set per-node passwords, configure per-node session filters, and attach VNC/RDP machines to a node or a session.

Passwords are a deliberate zero-trust design: node passwords live in the browser's own storage, never in the server registry, and the dashboard never echoes them back.

---

## Multi-node fleets

Fleet management is just the `?node=<id>` parameter threaded through every dashboard page and wrapper route. The web tier resolves a node id against your registry and proxies the call to that node's API — the browser only ever talks to the dashboard box, and each node only ever needs to be reachable from that box (or from you, if you call the APIs directly).

The registry can mix sources. On a self-hosted box, nodes are plain JSON files (`BOT_NODE_FILES`). A Scorpio+ deployment can instead use the cloud registry, or both at once (`RUNTIMECFG_BACKEND=cloud,file`) — reads are unioned, so you see your private LAN nodes next to cloud-registered ones, and one backend being down is not fatal. Every node reports which source it came from.

### Nodes behind NAT: the mesh tunnel

A machine on a home connection or behind a corporate firewall cannot accept inbound connections — but it can dial out. `scorpiox-bot --connect` opens a reverse tunnel: the node holds a WebSocket open to a hub, and the hub forwards ordinary HTTP at `/node/<id>/<path>` back down that socket.

```bash
scorpiox-bot --connect                        # join the default mesh hub
scorpiox-bot --connect wss://my-hub.example/ws/join --name office-box
scorpiox-bot --connect --key <pre-shared-key> # or use a PSK instead of a login token
```

Credentials are picked up in order: `--token`/`--key`, `$SX_TOKEN`, `$SERVER_MESH_TOKEN`, then the token saved by `scorpiox-bot login`. From then on, the office box behaves exactly like a reachable node — no port forwarding, no VPN, no inbound firewall rule. There is also `scorpiox-bot mcp`, which exposes the machine itself as a private MCP host over the mesh, letting cloud AI clients reach your local tools.

---

## Integrating AI agents and scripts

Because every route is HTTP and JSON, the fleet is programmable from anything:

- **Spawn-and-ask from CI.** `POST /sessions` to start an agent on a fresh checkout, `POST /inbox` with the task, then poll `/conversation?id=<id>&after=<n>` until the job is done, and `DELETE /sessions?id=<id>` to clean up.
- **Supervise with SSE.** Subscribe to `/hashes_sse` for a lightweight "new message appeared" firehose, `/thinking_sse` for the busy flag, and `/callbacks_sse` for the timer list — then fan out one connection per machine.
- **Let an agent drive the fleet.** The same credentials and JSON contract mean an AI assistant can manage your other AI sessions: list what is running, read transcripts, interrupt a runaway generation, queue follow-ups. Scheduled work is first-class — see the [callbacks page](callbacks.md) for how timers keep an agent moving.
- **MCP plugins.** Each API node ships a connector router that exposes installed plugins to MCP clients as a single server entry, so tool surfaces stay small no matter how many plugins a node has. See the [MCP page](mcp.md).

---

## Operational notes

- **Ports.** `8150` (API) and `8155` (web) by default; both are configurable (`--api-port`, `-p`). Put TLS in front with any reverse proxy — the daemons speak plain HTTP and `scorpiox-server` handles the serving details, as described on the [server page](scorpiox-server.md).
- **Health checks.** `scorpiox-bot status` and `GET /api/ping` are the two quick probes.
- **Session state is files.** Conversation, stats, callbacks, previews, and titles all live under each session's own folder. Back up the codebases directories and you back up everything the fleet knows.
- **Security.** Prefer header auth over query parameters, mint tickets rather than embedding passwords in stream URLs, and keep the node password out of shell history (use `$BOT_PASSWORD`).

---

## Quick recipes

**Watch an agent from your phone.** Open the dashboard over your tunnel or LAN, tap the session, and use the chat view. The PNG screen view is the fallback when you want to see the whole TUI without a keyboard.

**Interrupt a runaway generation.** `POST /inbox?id=<session>` with `{"text":"","mode":"interrupt"}` — the agent cancels cleanly through the same path as pressing Escape, without a junk message landing in the transcript.

**Queue instructions for a machine that is busy.** `POST /queue` with the project and message; the machine picks it up when its agent goes idle. Browse and edit the queue from the dashboard's Quick Messages page or from any client over REST.

**Add a second box to the fleet.** Run `scorpiox-bot` on it, add one entry to the nodes registry on the first box, done. If it sits behind NAT, give it `--connect` instead and let the mesh do the networking.

---

## Related pages

- [scorpiox-server](scorpiox-server.md) — the native binary that serves both SCORPIOX BOT tiers, with JWT auth and the mesh worker/hub contract in full.
- [MCP](mcp.md) — connecting SCORPIOX CODE to remote tool servers over MCP, including the per-node connector router.
- [MCP Server](mcp-server.md) — turning a folder of scripts into tools any MCP client can call, hosted by scorpiox-server.
- [Traffic Logging](traffic-logging.md) — API traffic logging for transparent remote call auditing.
