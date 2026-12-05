# Remote Agent Control and Fleet Management with SCORPIOX BOT

You are running SCORPIOX CODE sessions on one machine, then on five more — and the question stops being "can the agent finish the task" and becomes "how do I see what every agent is doing from anywhere, dispatch work without SSH, and drive them from my own scripts?"

**SCORPIOX BOT** answers with two small native binaries and nothing else: `scorpiox-bot-api`, a stateless headless HTTP API over your agent session files, and `scorpiox-bot-web`, a pure-C web dashboard for the same data. Both are ordinary executables served by [scorpiox-server](scorpiox-server.md) — the same single binary you already use to host sites. No database server, no Python runtime, no framework to patch. Run the API tier where the sessions live, point the web tier at the API (or at nodes of its own), and every SCORPIOX CODE session on your fleet becomes a URL: listable, streamable, typeable into, and automatable over JSON.

Docs for SCORPIOX CODE @ `abaad58`.

> **The whole idea in one line:** one headless JSON API for automation and one web UI for humans, both served as plain executables — sessions become HTTP endpoints, terminals become SSE streams, and a whole fleet becomes a node registry.

---

## Architecture at a glance

| Piece | What it is | What it gives you |
|---|---|---|
| `scorpiox-bot-api` | Stateless HTTP API, one executable per route, served by scorpiox-server (CGI contract) | Machine-facing control: list sessions, read conversations, send prompts, stream terminals, peek screens — all JSON or SSE |
| `scorpiox-bot-web` | Pure-C web frontend, also just executables served by scorpiox-server | Human-facing dashboard: dark-theme single page, live terminal chat, multi-node selector, server management |
| Node registry | Your list of bot nodes (cloud via SCORPIO+, or plain JSON files on disk) | The fleet view: `/servers`, node health, relay reachability |
| `scorpiox-bot --connect` | Supervisor that keeps a node registered and its mesh tunnel alive | A node that shows up in the fleet dashboard and survives reboots |

Nothing deployment-specific is compiled in. Every URL, backend, and identity knob is an environment variable — unset means the feature is simply absent, so the same binaries run on your laptop, in a container, or on the public cloud.

---

## The headless API: every session is an endpoint

The API is stateless. It reads live session state from the terminal multiplexer and joins it with the session directories on disk, so a route call never mutates anything except when you explicitly send input.

The core routes:

| Route | Method | What it does |
|---|---|---|
| `/sessions` | GET | Live sessions joined with their conversation data — `{id, model, provider, start_time, cwd, updated, size, tmux?}` — sorted newest first |
| `/conversation` | GET | Full transcript for a session, or an incremental slice with `?id=<session>&after=<n>` |
| `/send` | POST | Deliver a prompt to a running session (`?id=<session>`, body = message text) |
| `/peek` | GET | One-shot terminal render: `format=json`, `format=png` (raster image), or `format=raw` |
| `/peek_sse` | GET | Server-Sent Events stream of terminal snapshots — base64 PNG frames emitted only when the screen changes |
| `/stream` | GET | SSE stream of raw ANSI terminal frames, roughly 12 FPS while changing and near-zero CPU while idle |
| `/servers` | GET/POST/DELETE | The node registry: list, add, remove fleet nodes |
| `/auth_ticket` | POST | Mint a short-lived (30 s) signed ticket for embedding SSE and WebSocket URLs |

### Why SSE for live views

Terminals change fast, but a browser or a script does not need every redraw. The two streaming endpoints solve the same problem two ways:

- **`/stream`** ships raw ANSI text frames. Feed them to an xterm-compatible viewer and you have a live terminal you can also type into.
- **`/peek_sse`** ships raster PNG snapshots rendered in-process in about 5 ms. Ideal for dashboards, thumbnails, and any client that cannot parse ANSI — an `<img>` tag is a complete live terminal.

Both push only on change: an idle session costs almost nothing, which is what makes it practical to leave a fleet-wide dashboard open all day.

### Sending work remotely

`POST /send` with the message as the body is the entire dispatch contract. That is enough for a cron job to file a task, a chatbot to drive an agent, or another agent to delegate to one:

```bash
curl -X POST "https://bot.example.com/send?id=nightly-refactor" \
  -H "Authorization: Bearer $SX_TOKEN" \
  --data "Rebase onto main, run the test suite, and report failures."
```

Read the result the same way a human does — poll `/conversation?id=...&after=<n>` for new messages, or watch `/stream` while the agent works.

---

## Authentication

The API speaks the house auth pattern: the same JWTs issued by the SCORPIO+ auth service (`auth.scorpiox.net`), verified with the same key and issuer. Two delivery modes:

- **Bearer token** — `Authorization: Bearer <token>` for scripts, mobile apps, and agent-to-agent calls.
- **Cookie** — the `sx_token` browser cookie for anything served to a logged-in human.

Every route enforces the same check: no or invalid token means `401`; a valid token without the `bot` permission means `403`. Permissions are admin-managed per user, so access to the fleet is a permission grant, not a shared password.

For URLs that cannot carry headers — an `<img src>` on a PNG stream, a WebSocket connection — `POST /auth_ticket` mints a 30-second signed ticket you append to the URL instead. It is deliberately short-lived and stateless: no session to revoke, nothing to store.

### Self-hosting without SCORPIO+

Running your own instance with no auth service in front? Set `BOT_SINGLE_USER=<guid>` and the box names one implicit owner: every route accepts local requests as that user, and the JWT flags become optional. A signed-in user still wins when present, so the same deployment can serve its owner via real JWTs and fall back to the single-user identity for everyone else.

---

## The web dashboard

`scorpiox-bot-web` is the human surface: a dark-theme single page with a real-time message stream, a multi-node selector, an add-server modal, and a fullscreen xterm.js terminal per session with zero shell clutter. It talks to the same JSON endpoints the API serves — the dashboard is just a client.

Two design choices matter if you plan to integrate with it:

- **`?format=json` on every route.** Every page answers a browser and a machine from the same URL. The dashboard's own node discovery is `fetch('/servers?format=json')` — the same call your scripts make. One URL, both audiences, no scraping layer.
- **Zero-trust credentials.** Server passwords and secrets are never stored server-side; they live only in the client browser's `localStorage`. The registry stores node identities, not node secrets.

---

## Multi-node clustering: the fleet view

A node is just a registered bot: a name, a base URL, and optional credentials, listed in the node registry. The registry has two backends, chosen by configuration:

| Mode | Storage | When to use |
|---|---|---|
| `file` | Plain JSON files under a directory you choose (default `/var/scorpiox-bot/nodes`) | Self-hosted: no account, no SQL, no network. The operator owns the files on disk; `POST`/`DELETE` are refused so the registry stays read-only from HTTP |
| `cloud` | SCORPIO+ RuntimeConfig via the KeyValue bridge | Accounts and sync: nodes follow the user across devices |
| `cloud,file` | Union of both, first backend listed wins an id collision | The best of both: cloud nodes plus private LAN nodes that never leave the network. One backend being down is not fatal — you still get the other's nodes |

Every node reports its `source` in `/servers?format=json`, so a mixed fleet is visible at a glance.

### Nodes behind NAT: the mesh

A node does not have to be reachable inbound. A mesh worker on the node dials **out** to a hub and opens zero inbound ports; the hub receives `GET /node/<id>/<path>`, forwards it down the existing tunnel, and streams the response back — POST bodies and SSE included. A machine behind home NAT, a container, or a corporate firewall becomes a fully reachable fleet node as long as it can make outbound connections. The full mesh contract is documented on the [scorpiox-server](scorpiox-server.md) page.

On the node itself, the cleanest setup is:

```bash
scorpiox-bot --connect
```

It supervises the mesh worker for you — wiring the token, the node id, and a parent-death shutdown so an orphaned tunnel can never outlive its supervisor — and the node appears in the SCORPIOX BOT fleet dashboard automatically. Workers pick up their token from `--token`, `SERVER_MESH_TOKEN`, the `SX_TOKEN` environment variable, or the `~/.scorpiox/auth.json` file written by `scorpiox-bot login`, so a machine already signed into SCORPIO+ needs no token plumbing at all.

### Raw-URL relay (LAN escape hatch)

For a trusted LAN you can also set `RELAY_ALLOW_RAW=1`, which lets `/relay?node=http://192.168.1.50:8150` reach a node by raw URL with no registry entry at all. It is intentionally a local-network feature and is never enabled on the public cloud.

---

## Client integration patterns

**Scripts and cron.** Bearer token plus `/sessions` and `/send` is the whole loop. No SDK, no signing library — HTTP and JSON.

**Other agents.** Because every route answers JSON, one SCORPIOX CODE session can drive the fleet: list sessions, peek a busy agent's screen as PNG, send a correction, stream until done. The `after=<n>` slice on `/conversation` keeps the transcript cheap to poll.

**Mobile or embedded apps.** Bearer auth from your login flow, `/peek_sse` for live views that need no terminal parser, and 30-second auth tickets for any URL that cannot carry a header.

**The browser dashboard.** Sign in, pick a node from the selector, and every session on that node is one click away — chat view, live terminal, or PNG peek.

---

## Running it

Both binaries run under scorpiox-server's CGI contract; there is nothing special to deploy. A minimal web-tier unit:

```ini
ExecStart=/usr/local/bin/scorpiox-server -p 8155 \
  -e SERVER_SCRIPT_DIR=/opt/scorpiox-bot-web \
  -e SERVER_ROUTE_PREFIX=/ \
  -e RUNTIMECFG_BACKEND=file \
  -e RUNTIMECFG_DIR=/var/scorpiox-bot/nodes \
  -e BOT_SINGLE_USER=00000000-0000-0000-0000-000000000001
```

The API tier runs the same way on the machine where the sessions live, in front of Caddy or any TLS terminator. Optional site URLs (`BOT_LOGIN_URL`, `BOT_ACCOUNT_URL`, `BOT_LOGOUT_URL`) are plain environment variables — unset, the corresponding UI affordance simply does not appear.

---

## Related pages

- [scorpiox-server](scorpiox-server.md) — the native binary that serves both SCORPIOX BOT tiers, and the mesh worker/hub contract in full.
- [MCP](mcp.md) — connecting SCORPIOX CODE to remote tool servers over MCP.
- [MCP servers](mcp-server.md) — turning any machine into an MCP tool server with the same binary.