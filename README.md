# Self-hosted T3 Code + Codex

A Docker Compose setup for running T3 Code and the Codex App Server on a Linux VPS. T3 Connect allows clients on different devices to access the same server-side development environment, with project files and session state retained on the server.

The architecture separates model traffic from command execution. A dedicated proxy handles model requests while the executor has its own outbound network.

## Architecture

```mermaid
flowchart TD
    Client["T3 Code Client"] -->|T3 Connect| T3["t3-codex"]
    T3 -->|Authenticated WebSocket| Core["codex-core"]
    Core -->|Model requests| Proxy["sing-box"]
    Proxy -->|Shadowsocks| SS["Shadowsocks server"]
    SS --> OpenAI["OpenAI"]
    Core -->|Command requests| Auth["codex-auth / Caddy"]
    Auth -->|Bearer token| Exec["codex-executor"]
    Exec -->|Direct egress| External["Git and other external services"]
    T3 -.-> Projects[("Shared project files")]
    Core -.-> Projects
    Exec -.-> Projects
```

| Service | Responsibility |
| --- | --- |
| `t3-codex` | Runs T3 Code and connects to the remote Codex App Server. |
| `codex-core` | Manages Codex sessions and model requests. No direct internet egress. |
| `codex-auth` | Forwards execution requests through Caddy, injecting a bearer token. |
| `codex-executor` | Validates the token and executes commands against the shared project workspace. |
| `sing-box` | Provides an HTTP proxy over a configured Shadowsocks connection. |

There are six Docker bridge networks, including four internal networks with isolated IPv4 gateway mode. Core and Executor do not share a network. Core reaches the proxy through its internal network and Executor through the Caddy control bridge. The example sing-box routing rules permit OpenAI and ChatGPT domain suffixes and reject other proxy destinations.

Core has no direct internet route. If the proxy is unavailable, the intended behavior is fail-closed rather than falling back to direct egress. Executor uses a separate internet-facing network. These are network-topology and traffic-routing controls, not a guarantee of application-level sandboxing.

No service publishes Docker host ports. MCP requests are relayed between the T3 service and Core through a source-restricted internal forwarder.

## Security and scope

- This is a personal-development reference deployment, not a hardened production multi-tenant sandbox.
- Executor can write to project files and reach the internet. Its seccomp, AppArmor and systempaths protections are disabled in this reference configuration to support the original execution environment. Do not execute untrusted code or expose this service publicly. Review and restore runtime protections wherever supported.
- The example does not block Executor from OpenAI or claim that all outbound traffic from every component is restricted to OpenAI.
- Both WebSocket connections use separate tokens. The executor receives the SHA-256 digest of its token, not the plaintext token. Caddy injects the token and binds to the designated internal control-network IP.
- Configure firewall rules, host access, patching, backups and any additional egress restrictions to suit your threat model.
- The repository contains no active configuration, credentials, session state, project files or deployment-specific host addresses. The IPv4 ranges in `.env.example` are illustrative RFC 1918 values, not infrastructure addresses to connect to.
- Container builds install current T3 and Codex releases; these are not version-pinned. Review upstream installation sources and pin tested versions before relying on reproducible builds.

## Prerequisites

- Linux host, Docker Engine supporting isolated bridge gateway mode, and Docker Compose supporting `gw_priority`.
- Bash and Python 3 on the host.
- A non-root user and a configured Shadowsocks server or static Outline access key.
- T3 and Codex credentials for your own installation.

## Clean installation

Run commands from the repository root as the non-root user who will own the data directories. Do not run these initialization steps on an existing installation without a backup.

### 1. Configure the environment and local state

```bash
umask 077
cp -n .env.example .env
chmod 600 .env
id -u
id -g
```

Edit `.env`: set `T3_UID` and `T3_GID` to the values above. Review existing Docker networks and host routes before choosing the four non-overlapping private subnets. Keep each static IP inside its corresponding subnet. The client subnet needs distinct addresses for T3 and Core. The control subnet needs a static address for Caddy.

Initialize the local directories and generate separate fresh tokens. The script refuses to run as root or overwrite existing token files.

```bash
(
  set -eu
  umask 077
  test "$(id -u)" -ne 0
  mkdir -p data/{core,executor,codex,t3} projects
  python3 - <<'PY'
import hashlib
import secrets
from pathlib import Path

core = Path("data/core/ws-token")
executor = Path("data/executor/ws-token")
digest = Path("data/executor/ws-token.sha256")
for path in (core, executor, digest):
    if path.exists() or path.is_symlink():
        raise SystemExit(f"Refusing to overwrite {path}")
core_token = secrets.token_hex(32).encode()
executor_token = secrets.token_hex(32).encode()
with core.open("xb") as f:
    f.write(core_token)
with executor.open("xb") as f:
    f.write(executor_token)
with digest.open("x") as f:
    f.write(hashlib.sha256(executor_token).hexdigest())
PY
)
```

### 2. Configure Shadowsocks

Either copy the example and edit its server, port, cipher and password:

```bash
umask 077
cp -n sing-box/config.example.json sing-box/config.json
chmod 600 sing-box/config.json
```

Or import a static Outline access key using the interactive helper:

```bash
python3 scripts/import-outline.py
```

The importer writes `sing-box/config.json`; use it only on a fresh setup or when deliberately replacing that configuration. Never commit your real key, proxy config or tokens.

### 3. Build and start

```bash
docker compose config -q
docker compose build t3-codex
docker compose up -d
docker compose ps -a
docker compose logs --tail 30
```

The shared image is used by T3, Core and Executor. The Compose config intentionally does not publish ports.

### 4. Connect your clients

In T3, select `/usr/local/bin/codex-remote` as the Codex App Server adapter, authenticate Codex using your own account, and connect your devices through T3 Connect. Projects are mounted inside the containers at `/home/t3-user/projects`.

T3 and Codex profile settings are not included. Configure your own MCP servers and verify that the local MCP relay and command execution work.

## Validation checklist

After configuration, verify the following on your own host:

- All five containers start and remain healthy enough for their intended use.
- T3 connects to Core, and a real request can reach the model via sing-box.
- Core cannot reach the internet directly; stopping the proxy prevents model requests without direct fallback.
- Executor can reach intended external services through its separate route.
- Stopping Executor prevents command execution instead of running commands inside Core.
- MCP tools and project files remain accessible as expected.
- Recreating containers preserves sessions and project files.
- No ports are published, and actual egress rules match the intended threat model.

Perform failure tests only when no important agent task is running; restart affected services afterward. This cleaned distribution has not been runtime-tested on your host.

## Persistent state and backups

| Local directory | Content |
| --- | --- |
| `projects/` | Project workspaces |
| `data/t3/` | T3 state |
| `data/codex/` | Codex sessions, local databases and authentication |
| `data/core/`, `data/executor/` | Connection token material |

The directories above, the real `.env`, real `sing-box/config.json`, logs and databases are excluded from Git. Back them up securely, using encrypted storage and restricted access. A source checkout does not restore an existing installation's sessions or credentials.
