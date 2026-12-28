# Install

[← Docs](README.md)

## What you need
- A **VPS** with a public IP, running Linux (Ubuntu 24.04 recommended). 1 vCPU and 512 MB RAM is enough.
- A **home or office PC** running Linux, with your website or service already working locally.
- Optional: a **domain name**.

## 1. Set up the relay (VPS)

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo sh
```

This:
1. installs Hfog TCP,
2. creates the relay settings and a secure certificate,
3. starts the relay service (it starts again on every boot),
4. opens port `7000` in `ufw` if `ufw` is active,
5. prints a connect token and the one line to run on your PC.

Name the token after the PC it is for:

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo sh -s -- --name home-server
```

If your VPS sits behind NAT and the public IP is detected wrong, pass it:

```bash
... | sudo sh -s -- --addr 203.0.113.10
```

## 2. Connect your PC (agent)

Copy the line the VPS printed and run it on your PC:

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo sh -s -- hfog_xxxxxxxx
```

This installs Hfog TCP, checks the token with the relay, connects, and enables start on boot.

**If Hfog TCP is already installed on the PC**, run this and paste the token when asked. The input is hidden, so the token is not shown on screen or saved in your shell history:

```bash
sudo hfog-tcp auth
```

## 3. Check

On either machine:

```bash
hfog-tcp status
```

On the VPS, `sudo hfog-tcp tokens` shows which PCs are connected.

## 4. Point your domain

Create DNS **A records** for your domain pointing at the **VPS IP**. See [Domains and SSL](domains-ssl.md).

## Update

Run the same install command again on each machine. Settings and tokens are kept.

## Install a specific version

```bash
curl -fsSL https://github.com/hostfog/hfog-tcp/releases/latest/download/install.sh | sudo HFOG_TCP_VERSION=1.0.0 sh
```

## Manual install

Download the package for your CPU from [Releases](https://github.com/hostfog/hfog-tcp/releases/latest):

```bash
sudo apt install ./hfog-tcp_linux_amd64.deb      # Debian, Ubuntu
# other distributions:
sudo install -m 755 hfog-tcp_linux_amd64 /usr/local/bin/hfog-tcp
```

Then run `sudo hfog-tcp token` on the VPS and `sudo hfog-tcp auth TOKEN` on the PC.
