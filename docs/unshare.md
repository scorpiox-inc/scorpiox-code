# Native Linux Container Runtime for AI Agents

SCORPIOX CODE ships with `scorpiox-unshare`, a rootless Linux container runtime written in pure C. It runs container images using kernel user namespaces — no Docker, no podman, no daemon, and no VM. Boot a container in milliseconds, bind-mount your project, publish a port, and go.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole thing in one line:**
>
> ```bash
> scorpiox-unshare debian-slim-latest
> ```
>
> That downloads the image once, extracts it, and drops you into a rootless container. On the next run it starts from the local cache — no network round trip.

---

## 1. Why unshare

A container for an AI agent should start as fast as a process. `scorpiox-unshare` gets there by using the kernel you already have:

- **User namespaces** give the container its own UID/GID space. The container's root is not your root — it maps to an unprivileged range on the host, so no root login, no daemon with elevated privileges, no `sudo`.
- **No daemon.** Docker and podman both need a long-running background service that owns the containers. `scorpiox-unshare` starts the container directly and it lives and dies with your command. Nothing to keep running, nothing to upgrade separately, nothing listening on a socket.
- **No VM.** Docker Desktop and podman machine run a Linux VM inside macOS/Windows and pay the boot cost plus a filesystem boundary. On Linux, `scorpiox-unshare` talks to the kernel directly.
- **Zero external dependencies.** One small binary. The only optional helper is `scorpiox-slirp4netns`, which ships next to the main binary and provides user-mode networking for isolated containers.
- **Seccomp hardening.** Every container gets a syscall filter that blocks dangerous syscalls before your command runs.
- **Fast boot.** Startup is a namespace clone plus an exec — the runtime prints per-step timing by default (`--no-perf` to silence, or `SCORPIOX_PERF=0`).

### Comparison at a glance

| | scorpiox-unshare | Docker / Docker Desktop | podman |
|---|---|---|---|
| Background daemon | No | Yes (dockerd) | No |
| VM layer | No | Yes on macOS/Windows (Docker Desktop) | Yes on macOS/Windows (podman machine) |
| Dependencies | Single binary + optional bundled network helper | Engine, containerd, runc | libcontainers stack |
| Isolation | User + PID + UTS + network namespaces, seccomp filter | Namespaces + cgroups + seccomp, rootless optional | Same family as Docker |
| Port publishing | `-p H:C`, `H+` for auto port | `-p` | `-p` |
| Memory limits | `--memory` via cgroups | cgroups | cgroups |
| GPU | `--gpu` NVIDIA passthrough | Requires toolkit setup | Requires toolkit setup |
| Image format | Plain `.tar` rootfs archives over plain HTTPS | OCI registry (Docker Hub) | OCI registry |
| Best for | Agents, one-off commands, minimal servers | Teams standardized on Docker | Desktop users wanting Docker CLI compatibility |

Honest limits: user namespaces need a kernel with them enabled (most modern distributions ship them; some enterprise kernels disable them — the runtime checks and tells you). There is no image layer cache like an OCI registry, no Docker Compose, and no Docker Hub image compatibility — images are `.tar` rootfs archives pulled from the SCORPIOX image server. If your workflow needs the Docker ecosystem, use Docker; if you need a container that starts instantly with nothing installed, use `scorpiox-unshare`.

---

## 2. The SCORPIOX CODE path (recommended)

SCORPIOX CODE uses `scorpiox-unshare` as its default container launch mode: when you start an agent in a tmux session, the agent runs inside a fresh rootless container automatically. The behaviour is controlled from your env file (see [SCORPIOX CODE env reference](scorpiox-env.md)):

| Config key | Meaning |
|---|---|
| `TMUX_LAUNCH_MODE=unshare` | Launch tmux agents in containers (this is the default on Linux) |
| `TMUX_UNSHARE_EXTRA_ARGS=` | Extra CLI args passed to every container, e.g. `--persist /data -p 8080:8080` |
| `TMUX_UNSHARE_NET_MODE=` | Empty = isolated network (default); `host` = share host networking |
| `TMUX_UNSHARE_VOLUME_MOUNT=` | Host path to auto-mount; empty auto-mounts your workspace paths |
| `TMUX_BIND_HOST_BINS=1` | Bind-mount host SCORPIOX binaries into the container instead of downloading them (default on) |
| `TMUX_BIND_USER_CONFIG=1` | Bind-mount `~/.claude` read-only as `/root/.claude` (default on) |
| `CONTAINER_PACKAGES` | Comma-separated packages to auto-install at container startup (detects apk / apt-get / pacman) |

For GUI images that ship a desktop, these extra keys apply:

| Config key | Meaning |
|---|---|
| `TMUX_GUI_FOREGROUND=1` | Run the agent in the foreground so it owns the terminal (default on) |
| `TMUX_GUI_VNC_PORT=0` | Publish the desktop's VNC port (5901) at this host port; 0 = disabled |
| `TMUX_GUI_VNC_BIND=` | Address the VNC port binds to; empty = all interfaces. Set `127.0.0.1` on shared networks — VNC in these images runs without a password |

---

## 3. Running any container

The runtime is harness-agnostic. Any agent binary or any command runs in it:

```bash
scorpiox-unshare <image>              # interactive shell
scorpiox-unshare <image> <command>    # one-off command
scorpiox-unshare --list               # list cached and available images
scorpiox-unshare --update <image>     # refresh a cached image
scorpiox-unshare --clean              # remove the extracted rootfs
```

Examples:

```bash
# Interactive shell in a Debian-based container
scorpiox-unshare debian-slim-latest

# One-off command
scorpiox-unshare scorpiox-alpine "uname -a"

# Bind-mount your project at /workspace
scorpiox-unshare --bind /home/user/project debian-slim-latest

# Mount extra paths, read-only where you want it
scorpiox-unshare -v /data:/mnt/data:ro debian-slim-latest

# Publish port 8080, and let "H+" pick the first free host port
scorpiox-unshare -p 8080:8080 -p 3000+ debian-slim-latest

# Memory limit and NVIDIA GPU
scorpiox-unshare --memory 40G --gpu debian-slim-latest

# Pass host environment values through
scorpiox-unshare -e API_KEY debian-slim-latest
```

### Images

Images are plain `.tar` rootfs archives served over HTTPS from `https://dist.scorpiox.net/container-images/`. On first use, an image is downloaded and cached under `~/.scorpiox/images`, then extracted to `~/.scorpiox/rootfs` — subsequent starts are fully local. Point `IMAGE_BASE_URL` at your own mirror to change the source. You can also pass a local `.tar` path directly: `scorpiox-unshare ./my-rootfs.tar`.

Two images are worth knowing:

| Image | Size | Use for |
|---|---|---|
| `debian-slim-latest` | ~78 MB | The recommended default. Full glibc + `apt`; runs Node/Python/glibc agent CLIs (`sx`, `codex`, `claude`, `opencode`, `grok`) |
| `alpine-latest` | ~8 MB | Minimal static tier. Static musl binaries and single-file SCORPIOX tools, zero glibc overhead |

### Options reference

| Option | What it does |
|---|---|
| `--home <path>` | Set the SCORPIOX home directory (env: `SCORPIOX_HOME`) |
| `--bind <dir>` | Bind-mount a host directory at `/workspace` |
| `--persist <dir>` | Bind-mount a host directory at `/persist` for caches that should survive |
| `-p H:C` | Map host port `H` to container port `C`; use `H+` to auto-pick a free host port |
| `-v H:C[:ro]` | Mount host path `H` at container path `C`, optionally read-only. Repeatable, up to 16 mounts |
| `-e KEY=VALUE` | Set a container environment variable. Repeatable |
| `--memory <limit>` | Memory limit via cgroups, e.g. `40G`, `512M` |
| `--gpu` | Pass through NVIDIA GPU devices |
| `--net host` | Use host networking (default is an isolated network namespace) |
| `--privileged` | Run with real root — no user namespace, full capabilities. Use only when you need it |
| `--no-overlay` | Force plain bind-mount mode instead of overlayfs |
| `--no-host-mounts` | Skip the default host mounts (env: `SCORPIOX_NO_HOST_MOUNTS=1`) |
| `--gui-foreground` | On GUI images, run the command in the foreground so it owns the TTY |
| `--no-perf` | Disable boot timing output (env: `SCORPIOX_PERF=0`) |
| `--verbose` | Debug output |
| `-h, --help` / `-v, --version` | Help / version |

### Networking

By default the container gets its own network namespace backed by slirp4netns: user-mode networking, no host ports open unless you publish them with `-p`. The runtime uses a system `slirp4netns` if installed, otherwise the bundled `scorpiox-slirp4netns` that ships next to the binary; choose with `SX_NET_BACKEND=auto|system|scorpiox`. Published ports bind to `0.0.0.0` by default — set `SX_PORT_BIND_ADDR=127.0.0.1` to keep them on loopback only (recommended for the passwordless VNC in GUI images). Use `--net host` to opt into shared host networking when isolation is not what you need.

---

## 4. Troubleshooting

- **"User namespaces available" check fails** — your kernel has user namespaces disabled (common on hardened enterprise kernels). Either enable them in the kernel or use `--privileged`, or run natively.
- **"No network helper found"** — isolated networking needs slirp4netns. Ship `scorpiox-slirp4netns` next to `scorpiox-unshare`, install the system `slirp4netns`, or start with `--net host`.
- **DNS timeouts** — bind the host resolver in: `-v /etc/resolv.conf:/etc/resolv.conf:ro`.
- **Stale image** — `scorpiox-unshare --update <image>` re-downloads and re-extracts; `--clean` forces a fresh extraction on next start.
- **Published port unreachable from another machine** — check the host firewall; with `SX_PORT_BIND_ADDR=127.0.0.1` only local connections (or SSH tunnels) work.

Related: [SCORPIOX CODE env reference](scorpiox-env.md) for the full config-key list, and [Docker guide](docker.md) if you want to run SCORPIOX BOT as a Docker node.