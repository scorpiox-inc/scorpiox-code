# Serving Sites with scorpiox-server

Most web deployment advice assumes you will assemble a stack: install a web server, configure virtual hosts, wire a reverse proxy, add an application framework, manage a runtime, and set up a deploy pipeline that copies files to a box. `scorpiox-server` — the HTTP server built into SCORPIOX CODE — collapses that stack into one native binary with no dependencies. You point it at a folder of Python scripts or native executables, and the file layout *is* the routing: each script you drop in becomes a URL route, served over HTTP or HTTPS-with-a-front-terminator, with built-in JWT authentication, git-push deployment, an MCP server mode, and a mesh transport for boxes behind NAT — all from the same binary.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** every script in a served folder is a route, deployment is a `git push`, authentication is a config line, and every page speaks both HTML and machine-readable JSON — one static binary replaces the whole traditional web stack.

---

## How scorpiox-server compares to the mainstream options

Operators evaluating how to serve a site usually reach for IIS, Apache, nginx, or ASP.NET Core Kestrel. Those are all capable — and all of them are *layers* that must be installed, configured, and kept alive separately from your application. Here is what that actually costs, and what `scorpiox-server` does differently:

| | IIS / Apache / nginx | ASP.NET Core (Kestrel) | scorpiox-server |
|---|---|---|---|
| What you install | Web server software, plus a runtime per app (PHP, Python/WSGI, FastCGI, .NET) | The .NET runtime and a published app | One native binary, zero dependencies |
| Routing model | Virtual hosts, rewrite rules, config files | An app framework with startup configuration and middleware | The file layout: script name = route name |
| Authentication | Modules or app-level code per stack | App framework middleware | Built-in JWT validation via config keys |
| Deployment | Copy/publish pipelines, restarts | Publish, restart, health probes | `git push` — the server polls and hot-reloads |
| Machine-readable API | Separate API layer or content negotiation you build | Separate controller/endpoint per route | Mandatory dual contract: every page answers HTML **and** `?format=json` |
| Reverse proxy | Usually required (TLS termination, static files) | Usually required | Optional — the mesh transport removes the need for open ports entirely |

The practical consequences:

- **No framework, no runtime.** A route is a Python script (`index.py`) or a native executable. Python and compiled binaries are already on the machine; nothing else is.
- **Routing is the file layout.** If `dashboard.py` exists, `GET {prefix}dashboard` runs it. There is no route table to maintain and no rebuild to add a page.
- **Deployment is a push.** Point the server at a git repository and every `git push` is a deploy: the server fetches and resets the working copy on an interval (10 seconds by default), no restart, no pipeline.
- **Auth is configuration.** JWT validation — signature, issuer, audience, cookie or Bearer token — is a handful of `SERVER_JWT_*` keys, not code you write.
- **The JSON contract is mandatory.** Sites built on this server serve every page twice: humans get HTML, machines get `?format=json`. Agents and scripts never need to scrape markup.

---

## Getting started

Run the binary with no arguments and it listens on port `8080` (default, settable with `SERVER_PORT` or `-p`), serving scripts from `./scripts` (default, settable with `SERVER_SCRIPT_DIR`):

```
scorpiox-server                     # listen on :8080, serve ./scripts
scorpiox-server -p 3000             # listen on :3000
scorpiox-server -e SERVER_PORT=9090 # override any config key on the command line
scorpiox-server -h                  # built-in help, always matches the binary you have
```

`-e KEY=VAL` overrides any configuration value for one run, which makes testing a setting as easy as retyping the command. `--bind <host>` (or `SERVER_HOST`) controls the bind address. All configuration keys read the same `scorpiox-env.txt` cascade described on the [configuration page](scorpiox-env.md) — server keys stack and override exactly like every other SCORPIOX CODE setting.

### Routing: the file layout is the routing

Given `SERVER_ROUTE_PREFIX`, the server maps requests to scripts like this:

| Request | What runs |
|---|---|
| `GET {prefix}` | `index` or `index.py` — the default page |
| `GET {prefix}dashboard` | `dashboard` or `dashboard.py` |
| `POST {prefix}api/save` | `api/save` script, with the request body available in a temp file (`POST_BODY_FILE`) |
| any unmatched path | `_fallback` or `_fallback.py`, if present (catch-all) |
| `GET /favicon.ico` | the favicon, when `SERVER_FAVICON` is set (base64 data or a file path) |
| `GET /api/ping` | health check |
| `GET /api/otp?a=NAME&s=SECRET` | TOTP code generation |

Script lookup searches the directories in `SERVER_SCRIPT_DIR` (a comma-separated list, first match wins; default `./scripts`) **in a fixed order: native executables first, then `.py`** — on Unix a `{name}` file with execute permission, on Windows `{name}.exe`. If two directories define the same script name, the first wins and the conflict is reported at startup, so you always know what is serving. Scripts always take precedence over static files; only when no script and no `_fallback` claims a `GET`/`HEAD` request does the static layer (below) get a look.

`SERVER_ROUTE_PREFIX` defaults to `/api/platform/websites/`. Set it to `/` when the server is the site's own origin and you want clean URLs: `/dashboard`, `/api/save`, and so on. Query-string handling for scripts is selectable with `SERVER_QUERY_STRING`: `raw` (as sent, CGI-standard) or `decoded` (the legacy whole-string decode).

### The dual contract: HTML plus `?format=json`

Sites built on `scorpiox-server` have one non-negotiable convention, and it is the feature the traditional stacks never give you for free: **every page serves two representations.** The default response is HTML for humans; the same route answers `?format=json` with machine-readable JSON for scripts, automation, and AI agents. Build your scripts to honor that contract — render HTML normally, and when `format=json` is requested, return structured JSON instead. The payoff is that any page you deploy is also an API with zero extra work: no framework, no content-negotiation middleware, no second endpoint to keep in sync. An agent that wants your dashboard's data asks for `dashboard?format=json` and gets it.

### Static files, streaming, and WebSocket relay

Three optional layers extend the script model:

- **Static files.** Set `SERVER_STATIC_ROOT=/path` and unmatched `GET`/`HEAD` requests are served as files from that root — CSS, images, downloads. `SERVER_STATIC_COOP_COEP=1` adds the COOP/COEP/CORP isolation headers (needed for things like SharedArrayBuffer); `SERVER_STATIC_RANGE=1` enables strong ETags, 304s, `If-Range`, and `Range` 206/416 partial responses; `SERVER_STATIC_CACHE=1` makes responses cacheable (hashed assets immutable, everything else no-cache) and implies the range support. The default is `no-store`.
- **Streaming.** `SERVER_STREAM_SCRIPTS` names scripts (for example `_fallback`) whose responses are streamed as they are produced: no response size cap, only the idle timeout applies. Request bodies are streamed too — `SERVER_MAX_REQUEST_MB` (default 200) is the cap, and large or chunked uploads are spooled to a `POST_BODY_FILE` temp file rather than buffered. `SERVER_MAX_RESPONSE_MB` (default 200) caps buffered responses, and `SERVER_SCRIPT_TIMEOUT` (default 300 seconds) kills a script that goes silent.
- **WebSockets.** A script listed in `SERVER_WS_SCRIPTS` may answer a WebSocket upgrade with an `X-Sx-Ws-Target: host:port` line, and the server relays the connection to that TCP target — enough to put a VNC or terminal service behind the same port.

### Guarding the door: IP whitelist, trusted proxies, CORS, JWT

Before any script runs, the server can filter by client identity:

- `SERVER_IP_WHITELIST=1.2.3.4,10.0.0.0/8` restricts access to specific addresses and CIDR ranges (empty = allow all).
- `SERVER_TRUSTED_PROXIES` lists the proxies allowed to supply `X-Forwarded-For`/`X-Real-IP`; set it to `none` to trust only the TCP peer address.
- `SERVER_CORS_ORIGIN` sets the cross-origin policy (`*` by default; `none` blocks cross-origin requests; or a specific origin).

Then comes **built-in JWT authentication**. Set `SERVER_JWT_SECRET` and the server validates HMAC-SHA256 tokens itself — before your script ever starts:

| Key | What it does |
|---|---|
| `SERVER_JWT_SECRET` | The secret — an inline string, or a `/`-prefixed path to read it from a file. Empty disables validation entirely. |
| `SERVER_JWT_ISSUER` / `SERVER_JWT_AUDIENCE` | Expected `iss` / `aud` claims; empty skips that check. |
| `SERVER_JWT_COOKIE` | Cookie name to read the token from (browser clients). An `Authorization: Bearer` header is always checked first. |
| `SERVER_JWT_CLAIMS` | Custom claim mappings, e.g. `permissions=X_USER_PERMISSIONS,role=X_USER_ROLE`. `sub` and `email` are always mapped to `X_USER_ID` / `X_USER_EMAIL` for your scripts. |
| `SERVER_JWT_PROTECT` | Comma-separated route prefixes that require a valid token, e.g. `/admin,/dashboard`. Unauthenticated requests get a 401 or a redirect. |
| `SERVER_JWT_PUBLIC` | Routes exempt from protection — whole path segments only, so `/assets` covers `/assets/x` but not `/assetsX`. A valid token on these routes is still exported to the script. |
| `SERVER_JWT_LOGIN_URL` | For browser clients: an unauthenticated HTML request is 302-redirected here instead of getting a JSON 401. |

The result is a site where protected pages, cookie-based browser logins, and bearer-token API access all work without a single line of auth code in your scripts — your script just reads `X_USER_ID` and `X_USER_EMAIL` (plus whatever claims you mapped) from its environment and renders accordingly.

---

## Deploying with git push

Git deploy mode turns your repository into the deployment pipeline. Start the server with `-r`:

```
scorpiox-server -r https://git.example.com/team/site.git            # track main (default branch)
scorpiox-server -r https://git.example.com/team/site.git -b dev    # track another branch
scorpiox-server -r https://git.example.com/team/site.git --poll 5  # check every 5 seconds (default 10)
```

The server clones the repository (depth 1) into a cache directory — `SERVER_GIT_CACHE_DIR` if set, otherwise the per-user cache (`~/.cache/scorpiox-server` on Linux, `%LOCALAPPDATA%\scorpiox-server` on Windows) — and then serves the working copy from it. On the poll interval it fetches and hard-resets to the tracked branch's latest commit. Deploying your site is therefore:

```
git push
```

That is the whole pipeline. No restart, no build step, no file-copy script. For private repositories, put the credential in `SERVER_GIT_PAT` (a personal access token, used to build an authenticated clone URL — keep it in your user-level config file, never in a project-committed one). `SERVER_GIT_POLL_INTERVAL` sets the poll period in seconds (default 10) and can be overridden per launch with `--poll`.

---

## MCP mode: the same scripts as agent tools

With `--mcp`, the scripts in the served folder *also* become Model Context Protocol tools over Streamable HTTP, so any MCP client — including other SCORPIOX CODE agents and the llama.cpp Web UI — can call them:

```
scorpiox-server --mcp -p 8888          # scripts served as HTTP routes AND as MCP tools
scorpiox-server --mcp-only -p 8888     # MCP tools only; direct script routes disabled
scorpiox-server -r <repo-url> --mcp    # git repo scripts as MCP tools
scorpiox-server --mcp --name myserver  # custom MCP server name
```

Each script's filename becomes the tool name, and a script can self-describe by supporting `--schema`: line 1 is the tool description, following lines are `param_name:type:description:required|optional`. The MCP endpoint is `POST /mcp` (JSON-RPC 2.0); `MCP_TOOL_EXCLUDE` hides tools by glob pattern, and `MCP_AUTH_TOKEN` (secret or file path) requires a Bearer token on `/mcp`. Full OAuth 2.1 support (RFC 9728/8414 discovery, PKCE, client credentials) is configured with the `MCP_OAUTH_*` keys — see the [MCP page](mcp.md) for the complete server and client picture. This is the same server that puts your scripts on the web; MCP mode is just a second door into the same tools.

---

## Mesh and hub: sites behind NAT, without open ports

The last piece of the surface is the transport itself. `scorpiox-server` can run in two mesh roles:

**Hub** — one public box aggregates worker sites:

```
scorpiox-server --hub -p 8080
```

The hub exposes `/ws/join` (workers dial in), `/mesh/nodes` (registry), and `/node/<id>/...` (request routing into workers). Set `SERVER_JWT_SECRET` on a hub to enable Scorpio+ tenant isolation: those endpoints then require a valid JWT, and every node ID is bound to the token subject that first registered it. `SERVER_MESH_NAME` sets the display name a node announces.

**Worker** — a site that opens no inbound port at all:

```
scorpiox-server --connect wss://hub.example.com/ws/join --id mynode
```

The worker dials *out* to the hub over `wss://` (TLS verified against the system CA store, or via `SERVER_MESH_CA_FILE`; `--insecure` / `SERVER_MESH_INSECURE=1` to skip verification) and the hub reverse-tunnels requests to it. Authentication to the hub is either a Scorpio+ JWT — `--token`, `SERVER_MESH_TOKEN`, the `SX_TOKEN` environment variable, or `~/.scorpiox/auth.json` — or a pre-shared key with `--key` / `SERVER_MESH_KEY` for self-hosted hubs. `--id` names the node (default: hostname); `SERVER_MESH_TIMEOUT` (default 300 seconds) caps tunnel request time.

Every mesh key has a config-file equivalent (`SERVER_MESH_HUB=1`, `SERVER_MESH_CONNECT=...`, and so on), so a site can be brought up by editing config alone. Note that the hub itself speaks plaintext — put a TLS terminator such as Caddy in front of it — and that worker URL schemes decide encryption: `wss://`/`https://` are TLS, `ws://`/`http://` are plaintext.

For an operator, this means the traditional reverse-proxy-plus-firewall-punching step disappears: a site can be published from a laptop, a container, or a box behind CGNAT by starting one process that dials the hub, while a hub box — or the hosted mesh — fronts it.

---

## Quick recipes

**Serve a site from a folder.** `SERVER_SCRIPT_DIR=/var/www/mysite`, `SERVER_ROUTE_PREFIX=/`, then `scorpiox-server`. Every script is now a URL.

**Deploy by pushing.** `scorpiox-server -r https://git.example.com/team/site.git --poll 5` — push to deploy, no pipeline.

**Protect an admin area.** `SERVER_JWT_PROTECT=/admin`, `SERVER_JWT_COOKIE=sx_token`, `SERVER_JWT_LOGIN_URL=/login`, and `SERVER_JWT_PUBLIC=/assets` so static files stay reachable.

**Publish without opening ports.** `scorpiox-server --connect wss://hub.example.com/ws/join --id web1 --token <token>` on the site box; the hub reverse-tunnels traffic in.

**Expose scripts to agents.** Add `--mcp` and point MCP clients at `http://host:port/mcp`.

**Make a page an API.** Keep the HTML renderer, honor `?format=json`, and every page you deploy gains a machine-readable twin for free.

See the [configuration page](scorpiox-env.md) for how these keys stack and override, and the [MCP page](mcp.md) for the client side and the full OAuth story.