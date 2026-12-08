# Hosting Streamable HTTP MCP Servers with scorpiox-server

You have a set of tools your agents should be able to call — a script that queries your database, a binary that talks to a device, a Python script that scrapes a page. The usual path to exposing them as MCP tools is to install a Node.js or Python MCP SDK, write a server class, register each tool by hand, manage a runtime and a dependency tree, and then bolt on authentication, TLS termination, and a deploy pipeline.

**scorpiox-server** skips all of that. It is the same single native binary you already use to serve sites and routes. You put your tools in a folder, point the binary at it, and every executable in that folder is now an MCP tool on a Streamable HTTP endpoint. Authentication (a static Bearer token or full OAuth 2.1 with PKCE), IP whitelisting, CORS restriction, process-tree cleanup on timeout, and git auto-deploy are all built in. No runtime to install on the host, no SDK to pin, no `node_modules` to audit.

Docs for SCORPIOX CODE @ `ddc4807`.

> **The whole idea in one line:** one native binary, zero dependencies, cross-platform — the folder listing is the tool list, the `--schema` output is the tool description, the exit code is the error flag, and auth, IP lock, CORS, timeout cleanup, and git deploy are all flags.

---

## How the mapping works

| You write | The server does |
|---|---|
| An executable (or `<name>.py`) inside `SERVER_SCRIPT_DIR` | Registers it as one MCP tool named after the file (without `.exe`/`.py`) |
| `./tool --schema` prints line 1 = description, lines 2+ = `param:type:description:required\|optional` | Parses it at startup and builds a proper MCP `inputSchema` (JSON Schema object) |
| `POST /mcp` with `tools/call` + `arguments` JSON | Runs the tool with the arguments as a JSON object on stdin |
| stdout | The tool result text |
| Exit code `0` | `isError: false` |
| Exit code non-zero | `isError: true` (the stderr/stdout text is still returned) |
| Idle for longer than `SERVER_SCRIPT_TIMEOUT` (default 300 s) | The server kills the process and its children, and returns a timeout error |

Keep helper modules outside the served folder — only executables in the folder become tools. Use `MCP_TOOL_EXCLUDE=helper-*,setup,*.bak` (glob patterns) to drop specific files from the tool list.

The protocol is MCP JSON-RPC 2.0 over Streamable HTTP on `POST /mcp`. The server accepts protocol versions `2025-06-18`, `2025-03-26`, and `2024-11-05` (it echoes back whichever the client requested among those, defaulting to `2024-11-05` for older clients). It handles `initialize`, `ping`, `tools/list`, `tools/call`, and `notifications/*` (the latter answered with HTTP `202 Accepted` and an empty body, per the Streamable HTTP spec). JSON-RPC `id` may be a string, integer, or `null`.

---

## Writing tool scripts

Any executable works: Bash, Python, C, Go, Rust, C# AOT. On Unix the file must be named `<name>` and executable (`chmod +x`), or `<name>.py` run via `python3`. On Windows the file must be `<name>.exe` or `<name>.py`.

The `--schema` convention:

```python
#!/usr/bin/env python3
import json, sys

if len(sys.argv) > 1 and sys.argv[1] == "--schema":
    print("Greet a user by name")
    print("name:string:Name to greet:required")
    sys.exit(0)

args = json.loads(sys.stdin.read() or "{}")
name = args.get("name", "").strip()
if not name:
    print("error: missing name")
    sys.exit(1)
print(f"Hello, {name}!")
```

Rules for `--schema` output:

- Line 1: the tool description (becomes the MCP tool `description`).
- Lines 2+: `param_name:type:description:required|optional`, where `type` is one of `string`, `number`, `integer`, `boolean`.
- Parameters marked `required` are listed in the schema's `required` array; parameters marked `optional` are still declared but not required.
- The schema command has a 5-second budget. If it times out or exits non-zero, the tool is still registered but with an empty description and no parameters — restart the server after editing a `--schema` to refresh, since tool discovery runs at startup.

Rules for the call itself:

- **stdin**: a JSON object containing the tool `arguments` (e.g. `{"name":"Ada"}`).
- **stdout**: the tool result text (plain text or a JSON string). Trailing whitespace is stripped.
- **exit code**: `0` = success; anything else = `isError: true` on the result.

---

## Launch modes

Server flags go on the command line (or via `-e KEY=VAL` / `scorpiox-env.txt`). They are consumed by `scorpiox-server` only and are **not** passed to your tool child processes — if a tool needs an environment variable, export it in the process environment (systemd `Environment=`, shell `export`, etc.).

### 1. Local / development (open, no auth)

```bash
scorpiox-server --mcp-only --name my-mcp -p 8888 \
  -e SERVER_SCRIPT_DIR=./tools \
  -e SERVER_ROUTE_PREFIX=/
```

- `--mcp-only` serves MCP and nothing else: direct CGI routes, `/api/otp`, the catch-all `_fallback`, and static files are all disabled. Only `POST /mcp`, the OAuth endpoints (when OAuth is on), and `GET /api/ping` remain. Use `--mcp` (without `-only`) only when you deliberately want CGI routes and MCP tools sharing one port.
- `--name my-mcp` sets the server name reported in `initialize` (equivalent to `MCP_SERVER_NAME=my-mcp` in config).
- `SERVER_ROUTE_PREFIX=/` is cosmetic for MCP mode (the MCP endpoint is always `/mcp`), but keeps the rest of the config tidy.

Endpoint: `POST http://127.0.0.1:8888/mcp`.

### 2. Private LAN (Bearer token + IP lock + no CORS)

```bash
# Generate a secret outside git
python3 -c 'import secrets; print(secrets.token_hex(32))' > /etc/my-mcp.token
chmod 600 /etc/my-mcp.token

scorpiox-server --mcp-only --name my-mcp -p 8888 \
  -e SERVER_SCRIPT_DIR=./tools \
  -e SERVER_ROUTE_PREFIX=/ \
  -e SERVER_SCRIPT_TIMEOUT=120 \
  -e SERVER_IP_WHITELIST=127.0.0.1,10.0.0.25 \
  -e SERVER_TRUSTED_PROXIES=none \
  -e SERVER_CORS_ORIGIN=none \
  -e MCP_AUTH_TOKEN=/etc/my-mcp.token
```

What each of those does:

| Flag | Effect |
|---|---|
| `MCP_AUTH_TOKEN=<secret\|/path/to/file>` | `POST /mcp` requires `Authorization: Bearer <token>`. The value may be inline or a path to a file; an unreadable or empty file fails fast at startup. Comparison is constant-time (no timing leak). |
| `SERVER_IP_WHITELIST=127.0.0.1,10.0.0.0/8` | Comma-separated IPs/CIDRs. Anything else gets `403 Forbidden`. |
| `SERVER_TRUSTED_PROXIES=none` | The whitelist checks the **strict TCP peer address** only. Spoofed `X-Forwarded-For` / `X-Real-IP` headers are ignored. (Set a CIDR list instead to trust specific proxies.) |
| `SERVER_CORS_ORIGIN=none` | No wildcard CORS headers, and any request carrying a cross-origin `Origin:` is rejected with `403`. |
| `SERVER_SCRIPT_TIMEOUT=120` | Idle timeout in seconds (no stdout output). Default is 300. On timeout the server sends `SIGTERM`, waits 100 ms, then `SIGKILL`s the tool (on Windows, the whole job object, so children are killed too) and returns a timeout error to the client. |

### 3. External / cloud MCP clients (TLS proxy + OAuth 2.1)

Cloud MCP clients (Gemini, Claude, ChatGPT, and the like) authenticate with OAuth 2.1 using `client_id` + `client_secret`, and they need a stable public URL. Put a TLS-terminating reverse proxy in front of `scorpiox-server`, then enable the built-in OAuth 2.1 authorization server:

```bash
scorpiox-server --mcp-only --name my-mcp -p 8888 \
  -e SERVER_SCRIPT_DIR=./tools \
  -e SERVER_ROUTE_PREFIX=/ \
  -e SERVER_SCRIPT_TIMEOUT=120 \
  -e SERVER_IP_WHITELIST=127.0.0.1 \
  -e SERVER_TRUSTED_PROXIES=none \
  -e SERVER_CORS_ORIGIN=https://mcp.example.com \
  -e MCP_PUBLIC_URL=https://mcp.example.com \
  -e MCP_OAUTH_CLIENT_ID=my-mcp \
  -e MCP_OAUTH_CLIENT_SECRET=/etc/my-mcp.oauth-secret \
  -e MCP_AUTH_TOKEN=/etc/my-mcp.token
```

OAuth 2.1 is opt-in and only activates when **both** `MCP_OAUTH_CLIENT_ID` and `MCP_OAUTH_CLIENT_SECRET` are set (setting just one fails startup). Each value may be inline or a file path. The `client_secret` doubles as the HS256 signing key for the tokens the server issues.

Endpoints served automatically (pure C, fork-safe and thread-safe across Linux / macOS / Windows):

| Endpoint | Standard |
|---|---|
| `POST /mcp` returning `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.example.com/.well-known/oauth-protected-resource"` when unauthenticated | RFC 9728 |
| `GET /.well-known/oauth-protected-resource` (and `/.well-known/oauth-protected-resource/mcp`) | RFC 9728 Protected Resource Metadata |
| `GET /.well-known/oauth-authorization-server` and `/.well-known/openid-configuration` | RFC 8414 Authorization Server Metadata |
| `GET/POST /oauth/authorize` | HTML consent page; `POST` verifies `client_secret`, preserves long encrypted `state` values, and redirects with a single-use `code` |
| `POST /oauth/token` | Grants: `client_credentials`, `authorization_code` (PKCE `S256` and `plain`), `refresh_token`. Client credentials accepted via `Authorization: Basic` or form/JSON body. |

Token semantics:

- Access tokens are HS256 JWTs, valid for `MCP_OAUTH_TOKEN_TTL` seconds (default 3600).
- Authorization codes are single-use (atomic consumption), valid for 120 seconds.
- Refresh tokens are valid for 30 days.
- `MCP_PUBLIC_URL` is the canonical external URL used in all metadata documents and the `WWW-Authenticate` header. If unset, it is derived from the `X-Forwarded-Proto` / `X-Forwarded-Host` (or `Host`) headers of the incoming request, falling back to `http://localhost:<port>`.
- `MCP_OAUTH_REDIRECT_URIS=https://client.example/cb,https://...` is an optional `redirect_uri` prefix allowlist. Without it, any `https://` URI (or `http://localhost` / `http://127.0.0.1`) is accepted.
- Use `SERVER_CORS_ORIGIN=https://mcp.example.com` (not `none`) so the same-origin browser `POST /oauth/authorize` consent step succeeds while third-party origins are still blocked with `403`.

Both the static Bearer token and OAuth 2.1 access tokens are accepted on `/mcp` — either one passes authentication, so you can keep a trusted-CLI path (static token) while cloud clients use OAuth.

### 4. Git auto-deploy

```bash
scorpiox-server -r https://git.example.com/org/my-mcp-tools.git -b main --poll 10 --mcp-only -p 8888
```

- `-r <url>` clones the repo and serves it as the tool folder.
- `-b <branch>` tracks a branch (default `main`).
- `--poll <seconds>` sets the poll interval (default 10). When a new commit appears, the server pulls and re-serves automatically.
- `SERVER_GIT_CACHE_DIR` overrides where the clone lives. Default: `$XDG_CACHE_HOME/scorpiox-server` (or `~/.cache/scorpiox-server`, or a 0700 `/tmp/scorpiox-server-<uid>` on Linux/macOS); `%LOCALAPPDATA%\scorpiox-server` on Windows.
- `SERVER_GIT_PAT` supplies a personal access token for private repos.

Deployment is a git push. No CI, no reverse-proxy config, no runtime.

---

## Hardening checklist

The one rule that separates a toy server from a production one: **never ship an unauthenticated tool server on a network port.** Every tool is a process you execute with whatever arguments a client sends, so the security surface is the network, the IP, the origin, and the token.

1. **Auth first.** Enable `MCP_AUTH_TOKEN` and/or OAuth 2.1 (`MCP_OAUTH_CLIENT_ID` + `MCP_OAUTH_CLIENT_SECRET`). Generate secrets outside git and store them in `0600` files.
2. **IP lock.** `SERVER_IP_WHITELIST` with `SERVER_TRUSTED_PROXIES=none` (or your exact proxy CIDRs) so spoofed forwarding headers cannot bypass the whitelist.
3. **CORS.** `SERVER_CORS_ORIGIN=none` on LAN, or your exact origin for cloud/OAuth (never wildcard `*` on a public port).
4. **Timeouts.** `SERVER_SCRIPT_TIMEOUT` with the built-in process-tree cleanup means a hung tool cannot leak a process tree or pin a CPU.
5. **TLS.** Terminate TLS at a reverse proxy in front of the server on any public port, and set `MCP_PUBLIC_URL` to the public host.
6. **Least surface.** `MCP_TOOL_EXCLUDE` to drop helper/setup executables from the tool list, and keep `SERVER_SCRIPT_DIR` pointed at a folder containing only intended tools.

---

## Verify

```bash
curl -sS -X POST http://127.0.0.1:8888/mcp \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"jsonrpc":"2.0","id":"1","method":"tools/list"}'
```

Or use the SCORPIOX CODE MCP clients:

```bash
scorpiox-mcp-httpclient http://127.0.0.1:8888/mcp list
scorpiox-mcp-httpclient http://127.0.0.1:8888/mcp call greet '{"name":"Ada"}'
```

`GET /api/ping` returns `ok` and is a handy health check (it stays available in `--mcp-only` mode).

---

## Positioning against the mainstream stacks

| Stack | What it needs | What scorpiox-server does differently |
|---|---|---|
| Node.js `@modelcontextprotocol/sdk` | Node runtime, `npm install`, TS/JS server class, per-tool registration, a separate auth middleware, a deploy pipeline | One native binary; the folder listing is the tool list; auth/IP/CORS/timeout are flags |
| Python `mcp` (FastMCP) | Python runtime + venv, SDK pin, decorator registration, separate ASGI server + TLS | No runtime, no venv, no SDK pin; `--schema` output is the registration |
| A web framework (Express/ASP.NET) + MCP middleware | Runtime, framework, reverse proxy, JWT/OAuth wiring, static + API coexistence | Single binary where the file layout is the routing table and git push is the deploy |

The pattern across all of them is the same: a runtime to install, a framework to learn, a config file to write, a pipeline to maintain. `scorpiox-server --mcp` collapses that into one binary — and the same folder of scripts can simultaneously be served as HTTP routes (`--mcp` without `-only`) or as pure MCP tools (`--mcp-only`).

---

## See also

- For the MCP **client** side of SCORPIOX CODE (calling remote or local MCP servers, the OAuth 2.1 PKCE login, token caching), see [MCP 2.0 & OAuth 2.1 architecture](../../655c38f/en/mcp.md).
- For the full HTTP server surface (routes, JWT auth, mesh/inverted transport, static files, Wisp, proxy routes), see [Serving Sites with scorpiox-server](../../41b090b/en/scorpiox-server.md).
- For the configuration cascade (profiles, per-project files, environment overrides) that backs every flag above, see [Configuration and Profiles](../../41b090b/en/scorpiox-env.md).
