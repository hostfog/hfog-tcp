# Commands

[← Docs](README.md)

Commands that change settings need `sudo`. Every command has its own help with examples: `hfog-tcp <command> --help`. A typo gets a suggestion (`hfog-tcp stauts` → *Did you mean status?*).

## Relay (VPS)

### `hfog-tcp token`
Make a connect token. On the first run it also sets up and starts the relay.

| Option | What it does |
|---|---|
| `--name NAME` | Name for the token, e.g. the PC it is for |
| `--addr IP` | Public address put into tokens (if auto-detect is wrong) |
| `--port PORT` | Relay port, first run only (default `7000`) |
| `--force` | Allow making a relay on a machine that is already an agent |

### `hfog-tcp tokens`
List tokens with their ID, name, creation date and whether a PC is connected.

### `hfog-tcp revoke ID`
Block a token by ID or name. The PC using it is disconnected within a few seconds and stops retrying. Firewall ports opened for it are closed.

### `hfog-tcp relay remove [-y]`
Remove only the relay from this machine: its service, all tokens, its certificate and the firewall rules it opened. An agent on the same machine keeps working. `-y` skips the question.

## Agent (PC)

### `hfog-tcp auth [TOKEN]`
Save the token, connect to the relay and enable start on boot. Alias: `login`.

Leave `TOKEN` out and it asks for it in a hidden field (shown as dots with a character count). A cut-off or wrong paste is caught straight away and asked again, up to 3 times. Scripts can pipe it in: `echo "$TOKEN" | sudo hfog-tcp auth`.

| Option | What it does |
|---|---|
| `--name NAME` | Name shown on the relay (default: the PC's hostname) |

### `hfog-tcp add NAME PORT [LOCAL]`
Add a tunnel. `PORT` is the public port on the VPS. `LOCAL` is where it goes on this PC: a port (`8443`) or `host:port` (`192.168.1.20:80`). Without `LOCAL`, the same port is used.

| Option | What it does |
|---|---|
| `--proxy-protocol` | Send the visitor's real IP to the local server (PROXY protocol v1). Enable `proxy_protocol` on that server's listener. |

The relay allows public ports `80`, `443` and `1024-65535` by default. For lower ports, `add` warns you and suggests a high port. If the relay refuses a tunnel, only that tunnel is skipped; `hfog-tcp status` shows it with the reason and the fix.

Examples:

```bash
sudo hfog-tcp add panel 10001 8443
sudo hfog-tcp add printer 10002 192.168.1.50:631
```

### `hfog-tcp remove NAME`
Remove a tunnel. Alias: `rm`.

### `hfog-tcp list`
List tunnels. Alias: `ls`.

### `hfog-tcp logout`
Disconnect, delete the token and disable start on boot.

## Both

### `hfog-tcp doctor`
Checks this machine and prints a fix under each problem. On the VPS: relay service, relay port, certificate, tokens, firewall. On the PC: service, relay reachable (with latency), token, connection, and whether each tunnel's local service is actually running. Exits with code 1 if it finds a problem, so it can be used in scripts.

### `hfog-tcp completion bash|zsh|fish`
Prints the tab-completion script. The `.deb` installs it for all three shells. Plain-binary installs:

```bash
hfog-tcp completion bash | sudo tee /etc/bash_completion.d/hfog-tcp
```

### `--json`
`status`, `tokens` and `list` accept `--json` for scripts and monitoring.


| Command | What it does |
|---|---|
| `hfog-tcp status` | Relay: agents connected. Agent: connection, tunnels, connections and traffic. |
| `hfog-tcp logs` | Live logs from the service |
| `hfog-tcp restart` | Restart the service |
| `hfog-tcp uninstall [-y]` | Remove services, tokens and settings |
| `hfog-tcp version` | Show version |
| `hfog-tcp help` | Show all commands |

## Files

| Path | What it holds |
|---|---|
| `/etc/hfog-tcp/relay.yaml` | Relay settings and token hashes |
| `/etc/hfog-tcp/relay.crt`, `relay.key` | Relay certificate |
| `/etc/hfog-tcp/agent.yaml` | Agent token and tunnels |
| `hfog-tcp-relay.service`, `hfog-tcp.service` | systemd services |
