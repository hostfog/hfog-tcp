<p align="center">
  <img src="assets/readme-header.png" alt="Hfog TCP: host websites, SSH and panels from any machine" width="100%">
</p>

<p align="center">
  <a href="https://github.com/hostfog/hfog-tcp/releases/latest"><img src="https://img.shields.io/github/v/release/hostfog/hfog-tcp?label=release&color=c2410c&style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/linux-amd64%20%7C%20arm64-c2410c?style=flat-square" alt="Linux amd64 and arm64">
  <a href="https://github.com/hostfog/hfog-tcp/releases"><img src="https://img.shields.io/github/downloads/hostfog/hfog-tcp/total?color=c2410c&style=flat-square" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/encrypted-TLS-c2410c?style=flat-square" alt="TLS encrypted">
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#what-you-can-do"><b>Use cases</b></a> ·
  <a href="#ssh-to-your-pc"><b>SSH</b></a> ·
  <a href="#commands"><b>Commands</b></a> ·
  <a href="docs/README.md"><b>Docs</b></a> ·
  <a href="#faq"><b>FAQ</b></a>
</p>

---

**Hfog TCP** puts a machine at home or in your office on the internet, as if it had its own static IP. Host websites, reach it by SSH, open your control panel from anywhere. No static IP, no router setup, two commands.

A small relay on a VPS receives visitors and passes them to your machine over one encrypted connection that your machine opens itself.

<p align="center">
  <img src="assets/terminal-status.png" alt="hfog-tcp status showing a connected PC with four tunnels" width="720">
</p>

## Quick start

You need a Linux **VPS** with a public IP (the relay) and the Linux **PC** you want to put online.

**1. On your VPS**

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo sh
```

It installs Hfog TCP, starts the relay, and prints **one line** for your PC.

**2. On your PC**, paste that line. It looks like this:

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo sh -s -- hfog_xxxxxxxx
```

Your PC connects, and reconnects by itself after every reboot or network drop.

Already have Hfog TCP on the PC? Just run `sudo hfog-tcp auth` and paste the token when asked. The input is hidden.

**3. Check it**

```bash
hfog-tcp status
```

That's it. Visitors to the VPS IP now reach your PC.

> **Update any time:** run the same command again. Settings and tokens are kept.

## What you can do

| Goal | How |
|---|---|
| **Host websites** | Point your domain's DNS at the VPS IP. Ports 80 and 443 go to your PC. [Guide](docs/domains-ssl.md) |
| **SSH into your PC from anywhere** | `ssh -p 2222 you@VPS-IP` · [see below](#ssh-to-your-pc) |
| **Open your control panel remotely** | `sudo hfog-tcp add panel 10001 8443` → `https://VPS-IP:10001` |
| **Reach a device on your home network** | `sudo hfog-tcp add nas 10002 192.168.1.50:5000` |
| **Run any TCP service** | `sudo hfog-tcp add NAME PUBLIC_PORT LOCAL_PORT` |
| **Connect several PCs** | One token per PC: `sudo hfog-tcp token --name office-pc` on the VPS |

## SSH to your PC

The `ssh` tunnel is ready after setup: **VPS port 2222 → your PC's port 22**.

**On your PC (once):**

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

**From anywhere:**

```bash
ssh -p 2222 youruser@VPS-IP
```

Log in with your **PC's** username, not the VPS's. Port 22 on the VPS stays the VPS's own SSH.

**Shortcut:** add this to `~/.ssh/config` on your laptop, then just type `ssh home`:

```
Host home
    HostName VPS-IP
    Port 2222
    User youruser
```

More, including SSH keys and root login: [docs/ssh.md](docs/ssh.md)

## Features

| Feature | What you get |
|---|---|
| **No static IP needed** | Your home IP can change any time. Nothing to set up on the router. |
| **Two commands** | One on the VPS, one on your PC. Starts on boot and reconnects by itself. |
| **Encrypted and pinned** | TLS between relay and PC. Each token only trusts its own relay. |
| **Automatic firewall** | Tunnel ports open in `ufw` when your PC connects and close when removed. |
| **Revoke in seconds** | Block a lost or old PC with one command. |
| **Live status** | Connections, tunnels and traffic at a glance. |
| **Built-in doctor** | `hfog-tcp doctor` checks everything and tells you the exact fix. |
| **Real visitor IPs** | Optional PROXY protocol so your web server logs the real address. |
| **Home IP stays private** | Visitors only ever see the VPS address. |

## How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#fdeee7','primaryBorderColor':'#c2410c','primaryTextColor':'#1f2328','lineColor':'#c2410c','fontSize':'14px'}}}%%
flowchart LR
    V["Visitor"] -->|"yoursite.com"| R["Hfog TCP relay<br/>(VPS, public IP)"]
    R <-->|"encrypted connection<br/>opened from your PC"| A["Hfog TCP agent<br/>(your PC)"]
    A --> W["Web server :80 / :443"]
    A --> S["SSH :22"]
    A --> P["Control panel"]
```

Your PC connects **out** to the relay and keeps that connection open. The relay listens on the public ports and sends each visitor down that connection to your PC. Nothing ever connects **in** to your home network.

## Tunnels

Ready after setup:

| Tunnel | Public (VPS) | Your PC |
|---|---|---|
| `web` | `:80` | `localhost:80` |
| `https` | `:443` | `localhost:443` |
| `ssh` | `:2222` | `localhost:22` |

Add, remove and list:

```bash
sudo hfog-tcp add panel 10001 8443      # VPS :10001 → this PC :8443
sudo hfog-tcp remove ssh                # remove a tunnel
hfog-tcp list                           # show all tunnels
```

## Commands

**On the VPS (relay)**

| Command | What it does |
|---|---|
| `hfog-tcp token [--name NAME]` | Make a connect token (sets up the relay on first run) |
| `hfog-tcp tokens` | List tokens and which PCs are connected |
| `hfog-tcp revoke ID` | Block a token; its PC goes offline within seconds |
| `hfog-tcp relay remove` | Remove the relay from this machine |

**On your PC (agent)**

| Command | What it does |
|---|---|
| `hfog-tcp auth [TOKEN]` | Connect to the relay and start on boot (asks for the token if left out) |
| `hfog-tcp add NAME PORT [LOCAL]` | Add a tunnel |
| `hfog-tcp remove NAME` | Remove a tunnel |
| `hfog-tcp list` | List tunnels |
| `hfog-tcp logout` | Disconnect and delete the token |

**Both**

| Command | What it does |
|---|---|
| `hfog-tcp status` | Connection, tunnels and traffic (`--json` for scripts) |
| `hfog-tcp doctor` | Check the setup and print a fix for each problem |
| `hfog-tcp logs` | Live logs |
| `hfog-tcp restart` | Restart the service |
| `hfog-tcp uninstall` | Remove services, tokens and settings |

Every command has built-in help with examples: `hfog-tcp add --help`. Tab completion (bash, zsh, fish) and `man hfog-tcp` are installed with the package.

Every command and option: [docs/commands.md](docs/commands.md)

## Update and uninstall

**Update:** run the install command again on each machine. Settings and tokens are kept.

**Uninstall:**

```bash
sudo hfog-tcp uninstall
sudo apt remove hfog-tcp
```

## Requirements

| Need | Relay (VPS) | Agent (your PC) |
|---|---|---|
| **System** | Any Linux with a public IP | Any Linux (Ubuntu, Debian and others) |
| **CPU** | x86_64 or arm64 | x86_64 or arm64 |
| **Resources** | 1 vCPU, 512 MB RAM | Very light |
| **Ports** | `7000/tcp` + your tunnel ports | None to open |

## Documentation

| Guide | What it covers |
|---|---|
| [Install](docs/install.md) | Step-by-step setup on VPS and PC |
| [SSH](docs/ssh.md) | Log in to your PC from anywhere, keys, root |
| [Commands](docs/commands.md) | Every command and option |
| [Domains and SSL](docs/domains-ssl.md) | DNS records and free certificates |
| [Firewall](docs/firewall.md) | Ports, `ufw` and cloud firewalls |
| [Troubleshooting](docs/troubleshooting.md) | Fixes for common problems |
| [Uninstall](docs/uninstall.md) | Remove Hfog TCP cleanly |

## FAQ

<details>
<summary><b>Does my home IP need to be static?</b></summary>

No. Your PC connects out to the relay, so its IP can change at any time.
</details>

<details>
<summary><b>Do I need to open ports on my home router?</b></summary>

No. Only the VPS needs open ports.
</details>

<details>
<summary><b>Can I use one token on two PCs?</b></summary>

No. Each PC needs its own token: run `sudo hfog-tcp token --name pc2` on the VPS.
</details>

<details>
<summary><b>How do I get HTTPS?</b></summary>

Issue a Let's Encrypt certificate on your PC as usual. Port 80 comes through the tunnel, so the check works. See <a href="docs/domains-ssl.md">Domains and SSL</a>.
</details>

<details>
<summary><b>Why can't I log in as root over SSH?</b></summary>

Ubuntu blocks root password logins by default. Log in as your normal user and run <code>sudo -i</code>, or set up an SSH key. See <a href="docs/ssh.md">SSH</a>.
</details>

<details>
<summary><b>Why does a tunnel say "not opened"?</b></summary>

The relay allows ports 80, 443 and 1024–65535 by default. Other tunnels keep working; <code>hfog-tcp status</code> shows the exact fix, e.g. use port 10888 instead of 888.
</details>

<details>
<summary><b>What happens if the internet drops?</b></summary>

Your PC reconnects by itself as soon as the connection is back. Nothing to do.
</details>

<details>
<summary><b>Can I send email from my home server?</b></summary>

Hfog TCP forwards TCP ports, but home connections are usually blocked from sending mail. Use a mail service for email.
</details>

## Support

| Need | Where |
|---|---|
| Help and how-tos | [Docs](docs/README.md) · [Troubleshooting](docs/troubleshooting.md) |
| Questions and ideas | [Discussions](https://github.com/hostfog/hfog-tcp/discussions) |
| Something is broken | [Open an issue](https://github.com/hostfog/hfog-tcp/issues/new/choose) |
| Security problem | Email **support@hostfog.io** · [SECURITY.md](SECURITY.md) |

---

<p align="center">
  <sub>© 2026 HostFog Ltd · <a href="https://hostfog.io">hostfog.io</a> · support@hostfog.io</sub>
</p>
