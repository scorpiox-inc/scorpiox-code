# Host-Bash MCP Connector: Connect Cloud AI to Any Machine

Expose any Linux, macOS, or Windows machine as a private OAuth 2.1 MCP host with one command — zero inbound ports, 13 pure-C host tools, scoped collaborator grants, and live session streaming.

Docs for SCORPIOX CODE @ `4508851`.

> **The whole idea in one line:** one zero-dependency native binary opens an outbound Mesh tunnel (or local LAN HTTPS / stdio), authenticates Gemini, Claude, ChatGPT, and CLI MCP clients with OAuth 2.1, and exposes 13 pure-C shell, background-job, file, search, vision, and live-streaming tools with fail-closed security.

Looking for the MCP **client** side (connecting SCORPIOX CODE to external MCP servers)? See [Native MCP 2.0 & OAuth 2.1](/mcp). Want to expose your own custom `--schema` scripts as MCP tools? See [Hosting Streamable HTTP MCP Servers](/mcp-server). This page covers the turnkey **Host-Bash MCP Connector**.

---

## How It Works

Instead of opening firewall ports, configuring dynamic DNS, maintaining a reverse proxy, or installing a Node.js/Python MCP server stack on every box, `scorpiox-bot mcp` connects outbound over WebSocket to `wss://mesh.scorpiox.net/ws/join` and publishes a private Streamable HTTP endpoint at `https://mesh.scorpiox.net/mcp/<node_id>`.

Cloud AI clients (Gemini, Claude, ChatGPT) authenticate with OAuth 2.1 via SCORPIO+ (`auth.scorpiox.net`), send standard MCP JSON-RPC 2.0 calls to your node URL, and execute tools directly on your machine. Every call is redacted and streamed in real time to Live Audit SSE (`https://mcp-audit.scorpiox.net`) and Phantom Chat (`https://bot.scorpiox.net/mcp_chat`).

### Three Connection Modes

| Mode | Command | Inbound Ports | Auth & Isolation | Best For |
|---|---|---|---|---|
| **Mesh Cloud Connector (Recommended)** | `scorpiox-bot mcp --name my-workstation --cwd ~/projects --init-default` | None (outbound WSS) | OAuth 2.1 via `auth.scorpiox.net`, strict owner isolation, scoped collaborator grants | Gemini Web, Claude.ai, ChatGPT Connectors, machines behind NAT/CGNAT |
| **Direct LAN / Self-Hosted HTTPS** | `scorpiox-server --mcp-only --mcp-host-tools -p 8888` | Listening TCP port behind your TLS proxy | Fail-closed `MCP_AUTH_TOKEN` and/or built-in OAuth 2.1, `SERVER_IP_WHITELIST`, `SERVER_TRUSTED_PROXIES=none`, `SERVER_CORS_ORIGIN=none` | Air-gapped LANs, custom TLS reverse proxies, private VPCs |
| **Local stdio** | `scorpiox-bot mcp --stdio` (or `scorpiox-server --mcp-host-stdio`) | None (stdin/stdout) | Local OS user boundary | Local-only desktop/CLI MCP clients on the same machine |

---

## Quick Start: 3 Steps to Connect Your Machine

### Step 1: Install SCORPIOX CODE and Sign In

Install or update SCORPIOX CODE on your Linux, macOS, or Windows machine, then sign in with your SCORPIO+ account:

```bash
# Linux
curl -fsSL "https://get.scorpiox.net?platform=linux" | bash

# macOS
curl -fsSL "https://get.scorpiox.net?platform=mac" | bash

# Sign in to SCORPIO+ (automatic hourly session token rolling keeps long-running connectors alive)
scorpiox-bot login
```

On Windows PowerShell:

```powershell
iwr -useb https://get.scorpiox.net | iex
scorpiox-bot login
```

### Step 2: Start the Host-Bash MCP Connector

Run one command to register the machine on the Mesh and start serving all 13 built-in tools:

```bash
scorpiox-bot mcp --name my-workstation --cwd ~/projects --init-default
```

Key flags:

- `--name <label>`: Human-readable host name shown in your account dashboard and MCP tool descriptions.
- `--cwd <path>`: Default working directory for shell, file, search, and image tools (`MCP_DEFAULT_CWD`).
- `--init-default`: Opts in to the built-in proactive operator bootstrap instructions so cloud/mobile AI clients know how to operate the host with zero local config.
- `--mcp-dir <dir>`: Optional folder of extra `--schema` executable tools served alongside the 13 built-in host tools.
- `--logo <path|url>`, `--logo-dark <path|url>`, `--title <text>`, `--description <text>`, `--website-url <url>`, `--instructions <text>`: Customize connector branding in MCP client UIs.

To keep the connector running permanently after reboot:

```ini
# Linux systemd user/system unit (~/.config/systemd/user/scorpiox-mcp.service)
[Unit]
Description=SCORPIOX Host-Bash MCP Connector
After=network-online.target

[Service]
ExecStart=/usr/local/bin/scorpiox-bot mcp --name my-workstation --cwd /home/you/projects --init-default
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```

On macOS use a `launchd` `LaunchAgent` (`~/Library/LaunchAgents/net.scorpiox.mcp.plist` with `KeepAlive` set to `true`), and on Windows register a Scheduled Task running `scorpiox-bot.exe mcp --name my-workstation --cwd C:\projects --init-default` at startup or logon.

### Step 3: Connect Your Cloud or Local MCP Client

Open `https://auth.scorpiox.net/account` and scroll to **My MCP Servers & Credentials**. Your online node appears automatically with three copyable fields:

- **Server URL:** `https://mesh.scorpiox.net/mcp/<node_id>`
- **Client ID:** owner-bound confidential OAuth 2.1 client ID
- **Client Secret:** confidential OAuth 2.1 client secret (with reveal, copy, rotate, and instant-revoke controls)

Redirect URIs are pre-registered for Gemini Custom Apps (`/r/*`), Claude.ai, ChatGPT Connectors, and RFC 8252 ephemeral loopback ports (`127.0.0.1`, `localhost`, `[::1]`). The authorization server supports RFC 9728 protected-resource discovery, RFC 8414 / OIDC discovery, PKCE (`S256`), `authorization_code`, `client_credentials` (`scope=mcp node:*`), and `refresh_token`.

- **Gemini Web / Cloud MCP:** Open **Customize -> Connectors -> Create custom app**, paste the **Server URL**, expand **Additional settings** and paste **Client ID** and **Client Secret**, click **Trust & Link Account**, and complete SCORPIO+ sign-in.
- **Claude.ai / ChatGPT Connectors:** Add a custom MCP connector with the **Server URL**, **Client ID**, and **Client Secret**, then authorize via SCORPIO+.
- **Local / CLI MCP Clients (Gemini Desktop, Gemini CLI, Claude Code, Cursor, Codex):** Add the Streamable HTTP endpoint to `~/.gemini/config/mcp_config.json`, `~/.gemini/settings.json`, or your client's MCP config, or test directly from the terminal with `scorpiox-mcp-httpclient`:

```bash
# Verify OAuth 2.1 discovery metadata
curl -sS https://mesh.scorpiox.net/.well-known/oauth-protected-resource/mcp/<node_id>

# Verify tools/list using scorpiox-mcp-httpclient
scorpiox-mcp-httpclient https://mesh.scorpiox.net/mcp/<node_id> tools/list
```

---

## Built-In Tool Reference (All 13 Pure-C Tools)

Every tool is implemented natively in pure C with zero runtime dependencies and accepts an optional `session_id` (`[A-Za-z0-9._-]{1,64}`) to group calls into a live-streamed session.

| Category | Tool | Purpose & Key Parameters |
|---|---|---|
| **Session & Streaming** | `host_init_session` | Register a named session (`title`, optional `session_id`, `client_label`, `reply_target`) for live grouping and streaming. |
| **Session & Streaming** | `host_session_update` | Post a Markdown progress or narration update (`message`, optional `phase`, `progress`, `title`) between tool calls. |
| **Health & Bootstrap** | `host_ping` | Health check returning host label, hostname, OS, CPU count, uptime, free disk space, and available `scorpiox-*` tools. |
| **Health & Bootstrap** | `host_get_init_instructions` | Serve per-machine bootstrap instructions (`--init-default`, `--init-file`, `--create-init`, or named `MCP_INIT_PROFILES`) so cloud and mobile clients need zero local config. |
| **Shell & Jobs** | `host_bash` | Synchronous shell (`command`, `cwd`, `timeout_seconds` default `60` / max `300`, `shell`: `auto`, `bash`, `sh`, `pwsh`, `powershell`, `cmd`). 64 KB output cap and full child-subtree kill on timeout. |
| **Shell & Jobs** | `host_bg_bash` | Launch a detached long-running build, test, or deploy job; returns `task_id` and `pid` immediately so cloud MCP HTTP timeouts (60-120 s) never interrupt long work. |
| **Shell & Jobs** | `host_read_bg_output` | Incremental byte-offset output reader (`task_id`, optional `offset`, `max_bytes` up to `65536`) plus `running`, `exit_code`, and `elapsed_seconds`. |
| **Shell & Jobs** | `host_list_bg_tasks` | List all background tasks with status, PID, command, and runtime. |
| **Shell & Jobs** | `host_kill_bg_task` | Terminate a background task and its entire child process tree by `task_id`. |
| **Files, Search & Vision** | `host_create_file` | Atomic new-file creation (`file_path`, `content`); refuses to overwrite existing files and auto-creates parent directories. |
| **Files, Search & Vision** | `host_read_file` | Bounded line-range text reader (`file_path`, `start_line`, `end_line` max span `2000`, `max_bytes` up to `262144`); no shell execution, rejects binary files. |
| **Files, Search & Vision** | `host_grep` | Pure-C regex or literal file search (`pattern`, `path`, `literal`, `ignore_case`, `max_matches` default `100` / max `500`); no shell execution. |
| **Files, Search & Vision** | `host_read_image` | Read PNG, JPEG, WEBP, GIF, or BMP, auto-scale to `<=1568` px longest side within vision byte budgets (`max_dimension` `64-4096`, `format`, `quality`), and return MCP `ImageContent` plus metadata. |

### Custom Bootstrap Profiles & Extra Tools

- **Single bootstrap file:** Pass `--init-file /path/to/init.md` (or scaffold one with `--create-init`) so `host_get_init_instructions` delivers your project's runbook automatically.
- **Named profiles:** Set `MCP_INIT_PROFILES="default=/path/a.md,ops=/path/b.md"` to let clients call `host_get_init_instructions(profile="ops")`.
- **Custom tools alongside host tools:** Pass `--mcp-dir ./my-tools` to combine your own `--schema` executables with the 13 built-in `host_*` tools on the same endpoint.

---

## Security Model & Collaborator Sharing

### Fail-Closed Auth, Owner Isolation & Denylist

- **Fail-closed by default:** Host tools refuse to start or serve without valid authentication. On the Mesh Hub, every node is persistently bound to its owner's SCORPIO+ subject (`sub`), and rotating or deleting OAuth credentials on `auth.scorpiox.net/account` revokes active access immediately.
- **Built-in catastrophic-command denylist:** Enforced in pure C before shell execution. Blocks destructive system commands including `rm -rf /`, `rm --no-preserve-root`, `mkfs*`, `shutdown`, `reboot`, `poweroff`, Windows `Stop-Computer` / `Restart-Computer`, `format <drive>:`, `Remove-Item -Recurse <drive>:\`, and `git push --force` / `git push -f`.
- **Audit logging & secret redaction:** Every tool invocation is recorded as JSONL (`MCP_AUDIT_LOG`) with both write-time and read-time secret redaction, queryable by the node owner via `GET /mcp/audit` and `GET /mcp/audit/sessions`.

### Scoped Collaborator Grants (`scorpiox-bot mcp share`)

Share a machine with another SCORPIO+ user without sharing your account or exposing the whole filesystem:

```bash
# Grant read-only access confined to a single project directory for 7 days
scorpiox-bot mcp share \
  --node-id <node_id> \
  --sub <collaborator_sub> \
  --email collaborator@example.com \
  --role readonly \
  --cwd-prefix /home/you/projects/demo-app \
  --ttl 7d

# List active grants (add --include-expired for history)
scorpiox-bot mcp shares --node-id <node_id>

# Revoke immediately by grant ID or collaborator identity
scorpiox-bot mcp unshare --id <grant_id>
scorpiox-bot mcp unshare --node-id <node_id> --email collaborator@example.com
```

| Role | Allowed Tools | Notes |
|---|---|---|
| `readonly` (default) | `host_ping`, `host_get_init_instructions`, `host_list_bg_tasks`, `host_read_bg_output`, `host_read_file`, `host_grep` | Zero shell execution, zero file writes. |
| `operator` | All 13 built-in `host_*` tools | Full host operations within optional `--cwd-prefix` and denylist. |
| `full` | `*` (all 13 built-in `host_*` tools plus any custom `--mcp-dir` tools) | Only role permitted to use `--audit all`. |

Additional grant controls:

- `--tools <csv>`: Narrowing-only allowlist override (can restrict a role further, never widen beyond the role's ceiling).
- `--cwd-prefix <path>`: Canonicalizes paths and blocks `..` traversal and symlink escapes across `host_bash`, `host_bg_bash`, `host_create_file`, `host_read_file`, and `host_grep`.
- `--audit self|none|all`: Controls audit visibility (`self` default; `all` requires `--role full`).
- `--ttl <dur>`: Optional automatic expiration (`24h`, `7d`, `30d`, `3600s`).

---

## Live Session Streaming & Observability

Cloud AI tool loops become opaque when commands run in the background. The connector solves this with first-class session streaming:

1. At the start of a task, the client calls `host_init_session(title="...", client_label="gemini-web")` and receives a `session_id`.
2. Every subsequent `host_*` tool call passes that `session_id` so all actions group cleanly under one timeline.
3. Between milestones, the client posts short Markdown narration via `host_session_update(session_id, message, phase, progress)`.

Two live views stream these events in real time:

- **Live Audit SSE (`https://mcp-audit.scorpiox.net` / `https://auth.scorpiox.net/mcp-audit`):** Real-time `EventSource` stream of redacted tool calls, exit codes, durations, and session metadata, filterable per session.
- **Phantom Chat (`https://bot.scorpiox.net/mcp_chat`):** Displays live MCP sessions on the SCORPIOX BOT Fleet Hub alongside agent sessions, rendering tool calls, results, and milestone narration live with click-to-expand redacted commands and output.

---

## Comparison Against Alternatives

| Capability | SCORPIOX Host-Bash MCP Connector | Cloudflare Tunnel + Node/Python MCP | SSH / Tailscale + Custom Scripts | IDE-Bound Local MCP |
|---|---|---|---|---|
| **Inbound Firewall Ports** | Zero (outbound WSS Mesh) | Zero (outbound tunnel daemon) | VPN / SSH port exposure | Local only (no cloud AI access) |
| **Runtime Dependencies** | Zero (single pure-C binary) | `cloudflared` + Node.js / Python + SDKs | OpenSSH / Tailscale + shell glue | IDE + local runtime |
| **OAuth 2.1 for Gemini / Claude / ChatGPT** | Built-in (`auth.scorpiox.net/account` 3-copy card + PKCE) | Manual OAuth server + proxy wiring | Not natively compatible with Cloud MCP | Not applicable |
| **Long-Running Background Jobs** | Built-in (`host_bg_bash` + incremental offset reader + subtree kill) | Custom process manager required | Manual `tmux`/`nohup` scripting | Dies when IDE closes |
| **Scoped Collaborator Grants** | Built-in (`readonly`/`operator`/`full`, `--cwd-prefix`, `--ttl`, instant revoke) | Custom RBAC layer required | OS users + manual `sudoers`/chroot | Single local user |
| **Live Audit & Session Streaming UI** | Built-in (`mcp-audit.scorpiox.net` + `bot.scorpiox.net/mcp_chat`) | External logging stack required | Raw shell history / syslog | Local IDE output pane only |

---

## Troubleshooting & Status-Code Decoder

| Symptom / HTTP Status | Root Cause | Fix |
|---|---|---|
| `401 Unauthorized` | Missing/expired OAuth token, wrong token type, or `client_credentials` request missing `scope=mcp node:*`. | Re-link the connector in your AI client, or pass `scope=mcp node:*` for `client_credentials` flows. |
| `403 Forbidden` | Authenticated as a different SCORPIO+ account without a grant, tool not allowed by role/`--tools`, or path outside `--cwd-prefix`. | Verify owner account on `auth.scorpiox.net/account`, or inspect grants with `scorpiox-bot mcp shares`. |
| `404 Not Found` | Target node is offline, wrong `<node_id>`, or node was started without MCP mode. | Ensure `scorpiox-bot mcp ...` is running and copy the exact Server URL from `auth.scorpiox.net/account`. |
| `409 Conflict` | Requested `--node-id` is already claimed by another active node or account. | Choose a unique `--name` / node ID or stop the duplicate connector process. |
| OAuth consent says `Session token is expired` | Browser OAuth consent flow sat idle past the short consent window. | Restart the connector link flow in Gemini / Claude / ChatGPT and complete sign-in immediately. |
| Cloud MCP client times out mid-build | Synchronous `host_bash` exceeded the cloud client's 60-120 s HTTP timeout. | Launch builds/tests/deploys with `host_bg_bash` and poll incrementally with `host_read_bg_output`. |

---

## See Also

- [Native MCP 2.0 & OAuth 2.1](/mcp) — MCP client configuration, OAuth login, and glob filtering in SCORPIOX CODE
- [Hosting Streamable HTTP MCP Servers](/mcp-server) — Exposing custom `--schema` scripts with `scorpiox-server`
- [SCORPIOX BOT](/scorpiox-bot) — Fleet monitoring, headless C API, and Phantom Chat
- [SCORPIOX Server](/scorpiox-server) — Built-in native C HTTP server, routing, and git auto-deploy
- [Data Privacy](/data-privacy) — Zero-telemetry architecture and local data boundaries
