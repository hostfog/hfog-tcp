# SSH

[← Docs](README.md)

Log in to your PC from anywhere through the relay.

## How it is set up
After `hfog-tcp auth`, the `ssh` tunnel sends **VPS port 2222 → your PC's port 22**. Port 22 on the VPS stays the VPS's own SSH.

```bash
hfog-tcp list     # ssh  VPS-IP:2222 → 127.0.0.1:22
```

## 1. Install the SSH server on your PC

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
```

## 2. Connect

```bash
ssh -p 2222 youruser@VPS-IP
```

Use your **PC's** username and password.

On a phone, use any SSH app with **host** = VPS IP and **port** = 2222.

## Shortcut
Add to `~/.ssh/config` on your laptop:

```
Host home
    HostName VPS-IP
    Port 2222
    User youruser
```

Then connect with `ssh home`. `scp` and `rsync` work the same way:

```bash
scp file.zip home:~/
rsync -av ./site/ home:/var/www/site/
```

## Use an SSH key (recommended)

On your laptop:

```bash
ssh-keygen -t ed25519                       # only if you have no key yet
ssh-copy-id -p 2222 youruser@VPS-IP
```

Then turn off password logins on your PC:

```bash
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

Test in a **new** terminal before closing the old one.

## Logging in as root
Ubuntu blocks root password logins over SSH. Choose one:

**Log in as your user, then switch:**

```bash
ssh -p 2222 youruser@VPS-IP
sudo -i
```

**Or allow root with your key:**

```bash
# on your PC, after ssh-copy-id worked for your user
sudo mkdir -p /root/.ssh
sudo cp ~/.ssh/authorized_keys /root/.ssh/
```

Then `ssh -p 2222 root@VPS-IP` works with the key.

## Use a different port
Remove the default tunnel and add your own:

```bash
sudo hfog-tcp remove ssh
sudo hfog-tcp add ssh 22022 22
```

## Problems

| You see | Fix |
|---|---|
| `Connection timed out` | Allow 2222 in your VPS provider's firewall. Check `hfog-tcp status` says connected |
| `Connection refused` | Your PC is not connected, or the `ssh` tunnel was removed (`hfog-tcp list`) |
| `Connection closed` / `kex_exchange_identification` | No SSH server on your PC: install `openssh-server` |
| `Permission denied` | Wrong user or password, or root login is blocked (see above) |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Your PC was reinstalled. Run `ssh-keygen -R "[VPS-IP]:2222"` |
