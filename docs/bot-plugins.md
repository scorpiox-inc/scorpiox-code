# Plugins in SCORPIOX BOT: The BotMarket Plugin System

SCORPIOX BOT ships a dynamic plugin system: small native tools that appear inside the bot dashboard, install from the open [BotMarket](https://botmarket.scorpiox.net) catalogue with one click, update when a newer version exists, and disappear when you remove them — all without restarting any server. This page explains what a plugin actually is, how installation works on your node, how to browse and install from the in-product Marketplace, and how to author your own plugin.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** a plugin is a single native executable named `plugin_<name>` sitting in a directory on your node; the bot finds it, runs it on demand, and you manage the whole lifecycle from Settings -> Plugins.

---

## The trust model, stated plainly

A plugin is **not** a sandboxed widget, not a browser extension, and not an interpreter script. It is a native executable that runs on your node **with the node user's own permissions** — the same permissions the user running `scorpiox-bot-api` has. That is what makes plugins fast and dependency-free, and it is also exactly why the BotMarket publishes full source and checksums: you should know what code will run before you run it.

Two things keep this practical:

- **Discovery is zero-config.** The server resolves `plugin_*` executables on every request, so dropping a binary into a plugin directory takes effect immediately — no server restart, ever.
- **Every plugin is isolated to its user and node.** A plugin on one node is invisible to every other node; nothing is shared globally unless the operator deliberately deploys it that way.

---

## Plugin directories

The bot discovers plugins by scanning the node's plugin directories:

| Directory | Used when |
|---|---|
| `/workspace/.scorpiox/plugins/` | Preferred on BotCloud containers — it survives container restarts |
| `~/.scorpiox/plugins/` | The general default (Windows: `%LOCALAPPDATA%\scorpiox\plugins\`) |

Copy an executable named `plugin_<name>` into either directory (`plugin_<name>.exe` on Windows, plus `chmod +x` on Unix) and it shows up in Settings -> Plugins right away. No restart.

---

## Browsing and installing: Settings -> Plugins

Plugins have their own settings page since the November 2026 redesign: **Settings -> Plugins** (`/settings?sec=plugins`). It is no longer inside Settings -> Menus. Old links in the Settings -> Menus form are redirected to the new page automatically, so anything you have already published keeps working.

Pick a node with the node selector at the top of the page — everything below acts on that node. The page has three tabs:

| Tab | What it shows |
|---|---|
| **Installed (N)** | Every `plugin_*` executable the node reports, each with a master switch, placement chips, an **Open** link, a version pill, **Source**, and **Update** / **Remove** for BotMarket-managed plugins |
| **Marketplace (M)** | The full BotMarket catalogue, merged with this node's state: search, category chips, per-plugin summary, target OS pill, and an **Install** button (or **Installed**) |
| **Updates (K)** | Only the catalogue items with a newer version available. The tab is hidden while the count is 0 |

The toolbar also carries **Rescan** (re-read the node's plugin directories and refresh the catalogue) and **Open BotMarket** (opens the public catalogue site in a new tab).

### The install confirmation

Clicking **Install** opens the untrusted-native-binary modal first. Before anything is downloaded, it shows you exactly:

- **what code will run** (the plugin's published source and trust notice),
- **on which node** it will run,
- **at which commit** (the pinned source revision), and
- **with which SHA-256 digest** (the checksum of the exact artifact you will get).

You then have three choices:

1. **Install the prebuilt artifact** — the node downloads the verified binary for this node's OS and architecture.
2. **Install by building from the published source** — the node clones the pinned repository, compiles it locally, and runs the same verification before installing.
3. **Copy the agent prompt** — a ready-made prompt you can paste into your SCORPIOX CODE agent to clone, audit, customize and install the plugin by hand.

### What the installer verifies, in order

Whether the mode is `prebuilt` or `source`, the node-side installer never skips the checks:

1. Origin allowlist — only approved artifact hosts.
2. **SHA-256 digest check** against the published checksum.
3. **Executable magic-byte check** (a real ELF / Mach-O / PE binary, not an HTML error page).
4. A **`--meta` smoke test** — the binary is run once to prove it prints valid plugin metadata.
5. An **atomic rename** into the plugin directory, followed by a sidecar manifest that records what was installed.

The manifest is what makes a plugin **managed**: only a plugin the installer put there (with its `plugin_<id>.manifest.json` sidecar) can be updated or removed from the UI. A plugin you copied in yourself gets a **Local** badge in the Installed tab, is never overwritten by the installer, and if a managed install collides with your own file the installer offers an explicit **Replace (keeps a backup)** — your original is moved aside to a backup file, never silently deleted.

### Update and Remove

For a managed plugin, the Installed tab shows **Update** when a newer version exists (it also appears in the Updates tab) and **Remove** to uninstall. Removing deletes the binary and its manifest — and, for plugins with a background process, stops that process first so nothing keeps running from a deleted file. Pairing and configuration data owned by a connector survives removal unless you explicitly ask for a purge.

### Master switch and placement

Each installed plugin has:

- a **master switch** (`bot_plugin_<id>`) that turns the plugin off without removing it;
- three **placement chips** — **Hub**, **Session Card**, **Chat** — choosing where the plugin appears in the bot UI (Sessions Hub menu, session card, chat floating window).

---

## Published artifacts: six targets, pinned source

Every BotMarket plugin is published twice:

- **Prebuilt artifacts** under `https://dist.scorpiox.net/bot-plugins/` for six targets — `linux-x86_64`, `linux-x86_64-musl`, `linux-arm64-musl`, `macos-arm64`, `macos-x86_64`, `windows-x86_64` — each with a SHA-256 digest, plus a pinned `source.tar.gz`.
- **Auditable C99 source** at a pinned commit on `https://plugingit.scorpiox.net/scorpiox-bot-plugin-<slug>.git`.

On Linux x86_64 the installer prefers the **static musl build** (`linux-x86_64-musl`): it is a statically linked ELF with no dynamic loader or libc version assumptions, so the same binary runs on Alpine, Debian, Ubuntu, Arch and everything in between. That is why a node almost never needs a compiler — and why "build from source" is offered as an option, not a requirement.

The public catalogue itself is machine-readable: `https://botmarket.scorpiox.net/catalog/api?format=json` returns the full JSON catalogue (slug, id, version, category, trust notice, git repository and commit, build commands, per-target SHA-256 digests), and `https://botmarket.scorpiox.net/docs/llms.txt` is the agent-facing index.

---

## Deep links

Any plugin can be linked straight into the in-product installer:

```
https://bot.scorpiox.net/settings?sec=plugins&tab=market&install=<slug>
```

Add `&node=<nid>` to target a specific node. The tab accepts `installed`, `market` or `updates`, and `&install=<slug>` opens the confirmation modal for that plugin. Links in the older Settings -> Menus form (for example `/settings?sec=menus&tab=market&install=<slug>`) redirect to the new page, so bookmarks and shared links keep working.

---

## The source-first track

If you would rather not run someone else's binary unread, do the audit yourself — the market is designed for it:

1. **Clone** the plugin's public repository at its pinned commit (anonymous clone, no credentials needed).
2. **Read the source** and be able to state: every command it can run, every file it opens, every port or path it reads, and any outbound network call (the official set makes none).
3. **Customize** if you want — house rules ship with the market (see below).
4. **Compile and smoke-test**: build with the manifest's build command, then run `SX_PLUGIN_META=1 ./plugin_<name> --meta` — it must print `{"name":"...","desc":"..."}`.
5. **Install** by copying the binary into a plugin directory, or let the node's installer do the verification for you.

On a node with a full toolchain, choose **build from source** in the install modal and the node runs steps 1 and 4-5 itself. On a slim container where `cc` is unavailable, fall back to the prebuilt artifact — with the SHA-256 digest still verified.

---

## Writing your own plugin: the single-binary three-mode contract

Every plugin in the market is the same shape: one executable, no dependencies, three modes selected by how it is invoked.

| Mode | Invocation | Output |
|---|---|---|
| **Metadata** | `--meta`, or the environment variable `SX_PLUGIN_META=1` | `{"name":"Display Title","desc":"Short description"}` on stdout, exit 0 |
| **API / data** | a query string such as `?action=...` or `?format=json`, or POST | `application/json` |
| **HTML UI** | a plain GET | `text/html` — the tool's page, honouring `?embed=1` when rendered inside another page (hide the standalone top bar) |

The rules that matter:

- **Never emit `Content-Length` yourself** — the server computes it.
- Name helper binaries **without** the `plugin_` prefix, or they will be listed as UI plugins too.
- The market enforces short metadata: the title is **1-2 words**, the description is **15 characters or fewer**.
- The UI must be responsive down to 390 px, support dark and light via `prefers-color-scheme`, and load no external CDN scripts — plugin pages run offline, under a strict content-security policy.

That is the whole contract. If your tool implements exactly these three modes, it is a SCORPIOX BOT plugin — and it will install, update and render like every market plugin without any extra registration step.

---

## Where to go next

- [SCORPIOX BOT](scorpiox-bot.md) — the bot surface itself: nodes, sessions, chat, and how the web tier proxies to your nodes.
- [DOCKER](docker.md) — running your bot nodes as containers (BotCloud); the plugin directory that survives restarts lives there.
- The public catalogue and agent docs at `https://botmarket.scorpiox.net` — live plugin list, trust notices, and per-target digests.
