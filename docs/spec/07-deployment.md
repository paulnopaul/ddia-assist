# 07 Deployment

```mermaid
flowchart LR
    subgraph Host
        CD[Claude Desktop] -- "spawns: docker exec -i ddia ddia mcp" --> X
        B[Browser] -- "127.0.0.1:8080" --> X
        Vol[("volume ddia-data")]
    end
    X["container ddia<br/>ddia serve"] --- Vol
```

- **DEP-1** The service ships as one Docker image: a static Go binary on a distroless base, with SQLite built
  in through a cgo-free driver (FTS5 included).
- **DEP-2** `docker compose up -d` MUST be enough to start it. The port is bound to `127.0.0.1` only, and data lives in
  the named volume `ddia-data`. A named volume is used rather than a host bind mount like `./data`: on Linux, Docker creates a missing bind-mount
  directory owned by root, and the container's non-root user then can't write to it. To back up, see DEP-8.

```yaml
services:
  ddia:
    build: .
    image: ghcr.io/paulnopaul/ddia-assist:latest
    container_name: ddia
    command: ["serve"]
    ports: ["127.0.0.1:8080:8080"]
    volumes: ["ddia-data:/data"]
    restart: unless-stopped

volumes:
  ddia-data:
    name: ddia-data
```

- **DEP-3** Claude Desktop connects through a stdio bridge into the running container. There's nothing to install on the host:

```json
{
  "mcpServers": {
    "ddia": {
      "command": "docker",
      "args": ["exec", "-i", "ddia", "/ddia", "mcp"]
    }
  }
}
```

- **DEP-4** `/mcp` (streamable HTTP) is also served for clients that can reach localhost
  directly, such as Claude Code. If Claude Desktop gains localhost HTTP support, it can switch to the URL with no other changes.
- **DEP-5** There's no authentication, because of DEP-2's localhost binding. On a VM the tailnet ACL (DEP-13) is the
  boundary instead, and the service stays single-user without its own login. The book text only leaves the
  machine inside your own Claude conversations.
- **DEP-6** CI builds and tests on every PR and publishes the image to GHCR from `main`.
- **DEP-7** A `Makefile` is the one entry point for common tasks: `up`, `down`, `test`, `lint`, `vet`, `build`
  and `backup`. The Dockerfile's build stage MUST run `make lint vet test build`, and CI MUST run the same
  `lint`, `vet` and `test` targets, so a local run, CI and the image build check the same things.
- **DEP-8** `make backup` stops the `ddia` container if it is running, copies `/data` out of it into
  `backups/ddia-data-<UTC time>.tar.gz` on the host, and starts the container again only if it was running.
  Stopping first lets SQLite checkpoint its WAL, so the copy is consistent. The container MUST be started again
  even when the copy fails. `backups/` holds book text and is git-ignored. To restore, stop the container and copy
  the archive's `data/` back with `docker cp`.

## Private VM over a tailnet

Everything above describes running on your own machine. This section adds a second deployment: `ddia` on a
small VM that also runs other software (today a Telegram bot), reachable only from your own devices over a
[Tailscale](https://tailscale.com) tailnet. Nothing on the VM accepts connections from the public internet.
The local mode stays supported and unchanged.

One thing changes in kind: the database, and so the book text, now sits on a disk the VM provider controls. That is the
same trust you place in any rented server, but it is new compared with the laptop.

```mermaid
flowchart LR
    subgraph Laptop["Your laptop (tailnet node)"]
        CD[Claude Desktop]
        CC[Claude Code]
        BR[Browser]
    end
    subgraph VM["VM: tagged tailnet node, public inbound closed"]
        TS["tailscaled<br/>serve :443 HTTPS"]
        SSHD["sshd<br/>(tailscale0 only)"]
        subgraph P1["compose project ddia, network ddia"]
            X["container ddia<br/>127.0.0.1:8080"]
            Vol[("volume ddia-data")]
        end
        subgraph P2["compose project tgbot, network tgbot"]
            Bot["container tgbot<br/>no published ports"]
        end
        X --- Vol
    end
    CP["Control plane<br/>(Tailscale SaaS, or Headscale)"]
    TG["api.telegram.org"]

    BR -- "https://ddia-vm.&lt;tailnet&gt;.ts.net" --> TS
    CC -- "https://…/mcp" --> TS
    TS -- "http://127.0.0.1:8080" --> X
    CD -- "ssh ddia-mcp@ddia-vm<br/>forced command" --> SSHD
    SSHD -- "docker exec -i ddia /ddia mcp" --> X
    Bot -- "outbound only" --> TG
    Laptop -.-|"keys, ACLs, DNS<br/>(no book traffic)"| CP
    VM -.- CP
```

The tailnet replaces "it only listens on localhost" (DEP-5) as the trust boundary. Traffic between your devices is
end-to-end WireGuard; the control plane only hands out keys, ACLs and DNS names and never sees the book text.

### Control plane: hosted Tailscale or Headscale

The Tailscale clients are open source. The part that isn't is the coordination server. [Headscale](https://github.com/juanfont/headscale)
is an open-source reimplementation of that server, which you host yourself; the same Tailscale clients log in to it with
`--login-server`.

| | Hosted Tailscale | Self-hosted Headscale |
|---|---|---|
| What you run | Nothing beyond the clients | A Headscale server with a public HTTPS endpoint, plus optionally your own DERP relay |
| New attack surface | None on your side | One more internet-facing service to patch, back up and monitor. If it shares the VM, the VM has a public port again, which this section exists to avoid |
| Who you trust | Tailscale Inc. for coordination. A malicious or compromised control plane could add a node to your tailnet; [Tailnet Lock](https://tailscale.com/kb/1226/tailnet-lock) removes that by requiring your own devices to sign new nodes | Yourself and your Headscale host. No third party at all |
| `tailscale serve` HTTPS certificates | Yes, Let's Encrypt certificate for `*.ts.net` issued through the control plane | Not supported as of writing; you'd need your own domain and certificates, or plain HTTP inside WireGuard |
| Tailscale SSH, Tailnet Lock, admin UI | Yes | Partial or missing (verify the current release); no official web UI |
| Clients (macOS, iOS, Android) | Sign in and go | Supported, via a custom login server setting |
| Cost for this use | Free personal plan | A second small public host, or a shared one |
| If it goes down | Existing connections keep working; new logins wait | Same, but you are the on-call |

Honest summary: Headscale buys independence from a vendor at the cost of running exactly the kind of public service this
plan removes, and it loses the feature (`serve` certificates) that makes the HTTPS part trivial. For one person with a
laptop, a phone and one VM, hosted Tailscale with Tailnet Lock gives most of the trust benefit with nothing extra to run.
Moving to Headscale later is cheap: the clients and every requirement below stay the same, except DEP-12's certificate
source. A third option is plain WireGuard between the laptop and the VM: no control plane at all, but no MagicDNS,
certificates or ACL language, and every new device is a manual key exchange.

- **DEP-9** The VM deployment SHOULD use hosted Tailscale with Tailnet Lock enabled. Headscale MAY replace it; if it does,
  Headscale MUST NOT run on the same VM as `ddia`.

### Network exposure

- **DEP-10** The VM MUST accept no inbound connections from the public internet. This is enforced twice: by the cloud
  provider's firewall (security group) with no inbound rules, and by a host firewall that defaults to deny inbound and
  allows only `tailscale0`. The provider firewall matters because Docker writes its own iptables rules for published ports,
  which bypass `ufw`. Outbound stays open (Tailscale, package updates, GHCR, Telegram). Break-glass access is the provider's
  serial or web console, not a public SSH port.
- **DEP-11** The compose file for the VM MUST publish `ddia` on `127.0.0.1:8080` only, as DEP-2 already does, so the
  container is unreachable from other hosts even if the firewall is misconfigured. No container on the VM MAY use
  `network_mode: host`, and none MAY mount the Docker socket.
- **DEP-12** HTTPS comes from `tailscale serve --bg --https=443 http://127.0.0.1:8080` on the host. The UI and `/mcp` are
  then at `https://<vm>.<tailnet>.ts.net`. `tailscale funnel` MUST NOT be enabled: it would publish the service, and the
  book text, to the internet. The certificate's hostname appears in public Certificate Transparency logs, which reveals
  the tailnet name but nothing behind it.
- **DEP-13** The tailnet ACL MUST replace the default allow-all policy. The VM joins as a tagged node (for example
  `tag:ddia-vm`, which also turns off key expiry for it). Only your own user's devices may reach it, on ports 443 and 22.
  The tagged VM MUST NOT be allowed to open connections to any other node, so a compromised bot can't reach the laptop.

```json
{
  "tagOwners": { "tag:ddia-vm": ["autogroup:admin"] },
  "acls": [
    { "action": "accept", "src": ["autogroup:member"], "dst": ["tag:ddia-vm:443,22"] }
  ]
}
```

- **DEP-14** `ddia serve` MUST learn the address it is reached at from a flag or environment variable (for example
  `-public-url https://ddia-vm.<tailnet>.ts.net`, default `http://localhost:8080`) and use it wherever it prints a link,
  such as the import and plan URLs in MCP error messages, instead of the hard-coded `http://localhost:8080`.
- **DEP-15** The HTTP server MUST accept requests whose `Host` is the configured public host, behind `tailscale serve`.
  If the MCP SDK's DNS-rebinding protection rejects non-localhost hosts, the public host is added to its allow list
  rather than turning the protection off. (To verify when implementing.)

### Claude Desktop and Claude Code

Claude Desktop's remote connectors are called from Anthropic's cloud, not from the laptop, so they can't reach a
tailnet address. Making them work would need Funnel, which DEP-12 forbids. Desktop therefore keeps using a local stdio
command, as in DEP-3, but the command now crosses the tailnet over SSH.

- **DEP-16** Claude Desktop reaches the VM through SSH with a forced command. The VM has a dedicated user `ddia-mcp`
  whose only authorized key is restricted to running the MCP bridge:

```text
# ~ddia-mcp/.ssh/authorized_keys on the VM
restrict,command="sudo -n /usr/bin/docker exec -i ddia /ddia mcp" ssh-ed25519 AAAA… claude-desktop
# /etc/sudoers.d/ddia-mcp
ddia-mcp ALL=(root) NOPASSWD: /usr/bin/docker exec -i ddia /ddia mcp
```

```json
{
  "mcpServers": {
    "ddia": {
      "command": "ssh",
      "args": ["-T", "-i", "~/.ssh/ddia_mcp", "-o", "BatchMode=yes", "ddia-mcp@ddia-vm", "mcp"]
    }
  }
}
```

  `ddia-mcp` MUST NOT be in the `docker` group, because that group is root-equivalent; `sudo` allows exactly one
  command line instead. The key MUST be a separate key used for nothing else, so a leaked key can only open MCP
  sessions. This keeps DEP-3's model (stdio, a process per Claude session, no HTTP exposure of `/mcp` to Desktop) and
  needs nothing new on the laptop beyond an SSH key.
- **DEP-17** Clients that speak streamable HTTP themselves, such as Claude Code, MAY use
  `https://<vm>.<tailnet>.ts.net/mcp` directly. A stdio-to-HTTP bridge such as `mcp-remote` would also let Desktop use
  the URL, but it runs a third-party npm package on the laptop on every start, so it is not the default.

### Isolation from the other app

- **DEP-18** `ddia` and the Telegram bot MUST be separate compose projects, each with its own bridge network, volumes
  and env file, so neither container can reach the other by name or IP and neither can read the other's data.
- **DEP-19** The `ddia` service on the VM MUST run with `read_only: true` (with `tmpfs` for `/tmp`), `cap_drop: [ALL]`,
  `security_opt: ["no-new-privileges:true"]`, the image's non-root user, and memory and PID limits. The bot SHOULD get
  the same treatment. A compose override file (`compose.vm.yaml`) holds these settings so the local DEP-2 file stays
  simple.

```yaml
# compose.vm.yaml, used as: docker compose -f compose.yaml -f compose.vm.yaml up -d
services:
  ddia:
    image: ghcr.io/paulnopaul/ddia-assist:latest
    build: !reset null
    read_only: true
    tmpfs: ["/tmp"]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 512m
    pids_limit: 128
    command: ["serve", "-public-url", "https://ddia-vm.example.ts.net"]
```

- **DEP-20** Secrets (the bot's token, any future ones) live in per-project env files owned by the deploying user with
  mode `0600`, outside any git checkout. `ddia` itself has no secrets. Tailscale auth keys are one-off: used for
  `tailscale up` and not stored on the VM.

### Host hygiene

- **DEP-21** SSH is key-only (`PasswordAuthentication no`, `PermitRootLogin no`) and reachable only over `tailscale0`
  (DEP-10). The admin user and `ddia-mcp` use different keys.
- **DEP-22** `unattended-upgrades` (or the distribution's equivalent) installs security updates automatically, including
  Docker and Tailscale from their own repositories. Images are updated deliberately with `docker compose pull && up -d`,
  not by an auto-updater such as Watchtower.

### Backups

- **DEP-23** A nightly cron job runs `make backup` (DEP-8) on the VM. It stops `ddia` for a few seconds, so it SHOULD run
  at a time you are not studying. Archives older than 14 days are deleted on the VM.
- **DEP-24** Backups MUST also leave the VM, because the VM's disk is a single point of loss. The default is a pull from
  the laptop over the tailnet (`rsync ddia-vm:~/ddia-assist/backups/ …`), which needs no credentials on the VM. Pushing to
  object storage MAY be used instead, but only encrypted client-side (for example with `restic`), because archives
  contain book text.
- **DEP-25** Moving from local to VM is a backup and restore: `make backup` on the laptop, copy the archive over the
  tailnet, `docker cp` its `data/` into the stopped container on the VM as DEP-8 describes, then start it.
