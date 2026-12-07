# Run SCORPIOX BOT in Docker

Docker is the easiest way to run a **SCORPIOX BOT** node: one official image, one run command, and the node shows up in the SCORPIOX BOT web dashboard in a minute or two. This page takes you from "Docker is not installed yet" to a node you can control from your phone or another laptop.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole thing in one line:**
>
> ```bash
> docker run -it -v scorpiox-data:/root scorpioxinc/bot
> ```
>
> Log in once, set a node password once, and the node connects. The volumes make login and work survive restarts.

---

## 1. Install Docker

Install Docker Engine (Linux) or Docker Desktop (macOS, Windows) using the official guides — this page does not repeat their steps:

- Linux: the Docker documentation for your distribution at [docs.docker.com/engine/install/](https://docs.docker.com/engine/install/)
- macOS: [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
- Windows: [Docker Desktop for Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

Verify the install:

```bash
docker --version
```

Podman works too — the image and commands are the same.

## 2. Pull the image

The image is `scorpioxinc/bot`, published from the [scorpiox-bot-docker](https://git.scorpiox.net/SCORPIOX_INC/scorpiox-bot-docker) repo:

| Tag | What it is |
|---|---|
| `latest` | The newest release. This is the working image today (a minimal Alpine/musl image; the build verifies every binary in it loads). |
| `edge` | Newest untested build. The upstream repo currently marks the Debian-based build as the temporary working image; use it only if `latest` does not suit your host. |
| `<scorpiox version>`, e.g. `2026-10-13-0754` | Pinned release tags for rollback. |

Note: `latest` is currently built for x86_64 only.

```bash
docker pull scorpioxinc/bot:latest
```

## 3. Run the node

```bash
docker run -it -v scorpiox-data:/root -v scorpiox-code:/codebases scorpioxinc/bot
```

Two volumes, two jobs:

- **`scorpiox-data:/root`** — everything the node remembers: your Scorpio+ login, the node name and password, logs. Because it is a named volume, login and node setup survive container removal and restarts.
- **`scorpiox-code:/codebases`** — the projects folder. SCORPIOX CODE agents run with `/codebases` as their working directory.

To use projects you already have, mount the folder instead of the named volume:

```bash
docker run -it -v scorpiox-data:/root -v ~/projects:/codebases scorpioxinc/bot
```

Inside the container, the working directory is `/codebases`.

## 4. First run: three prompts

The entrypoint walks you through onboarding the first time (it detects this from the data volume) and skips it afterwards:

1. **Starter workspace** — you are asked whether to create a starter workspace (`bot-demo`) under `/codebases`. If `/codebases` already holds project folders you are offered the choice; otherwise the default is yes. The answer is remembered, and existing projects are never touched. (Set `SCORPIOX_CREATE_DEMO=y` or `SCORPIOX_CREATE_DEMO=n` to answer non-interactively.)
2. **Login** — `scorpiox-bot login` asks for your Scorpio+ account. The login is stored in the `scorpiox-data` volume, so you only do it once.
3. **Node password** — you choose a node password, typed at a prompt (never passed as an argument or environment variable). This is the password used to open the node from the SCORPIOX BOT web. The node name defaults to `<your-user-id>-docker`; you can change it with `-e SCORPIOX_NODE_NAME=my-node`.

Then the node connects to the mesh in the foreground. Press `Ctrl+C` to stop the container.

Because the node joins the mesh over an outbound connection, **no inbound port needs to be opened** — the container reaches out, and the SCORPIOX BOT web reaches you through the tunnel. From there, controlling sessions (launching, watching, typing) works exactly as described in [Remote control from the web](scorpiox-bot.md).

## 5. Run in the background, with restart

```bash
docker run -d --restart unless-stopped -v scorpiox-data:/root -v scorpiox-code:/codebases scorpioxinc/bot
```

`--restart unless-stopped` brings the node back after reboots and crashes. Follow the logs with:

```bash
docker logs -f <container>
```

## 6. Upgrading

```bash
docker pull scorpioxinc/bot:latest
docker stop <container> && docker rm <container>
# run the command from step 5 again
```

Your login and node settings are in the `scorpiox-data` volume, so they survive the upgrade. To roll back, pull a pinned version tag (e.g. `scorpioxinc/bot:2026-10-13-0754`) and run that instead.

## Where data lives

| Inside the container | Holds |
|---|---|
| `/root/.scorpiox` | Login token, node name and password (`bot-node.env`), logs |
| `/root/.claude` | SCORPIOX CODE settings for agents running in this container |
| `/codebases` | Projects and agent workspaces |

Secrets are only ever typed at prompts; the entrypoint never takes passwords as arguments or environment variables.

For how sessions run and are managed on a node, see the [SCORPIOX BOT](scorpiox-bot.md) page; for working with sessions inside a terminal multiplexer, see the tmux sessions guide linked from it.