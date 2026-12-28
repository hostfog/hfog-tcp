# Troubleshooting

[← Docs](README.md)

**Start with `sudo hfog-tcp doctor`** on both machines. It checks everything and prints the exact fix for each problem. `hfog-tcp status` shows the connection and `hfog-tcp logs` shows what is happening live.

## Install

### "waiting for automatic system updates to finish"
A new VPS installs updates for its first minutes. The installer waits up to 5 minutes. Let it finish.

### "dpkg: error: parsing file '/var/lib/dpkg/updates/0000'"
A system update on the VPS was cut off earlier (crash, reboot or full disk), leaving the package database half-written. Fix it, then run the installer again:

```bash
df -h /                                # make sure the disk is not full
sudo cp -a /var/lib/dpkg /root/dpkg-backup
sudo rm -f /var/lib/dpkg/updates/*
sudo dpkg --configure -a
sudo apt-get update && sudo apt-get -f install -y && sudo apt-get upgrade -y
```

### "download is damaged (checksum mismatch)"
The download was cut off. Run the command again.

## Connecting

| Message | Fix |
|---|---|
| `can't reach the relay … timed out` | Allow `7000/tcp` in the VPS firewall and the provider's control panel firewall |
| `can't reach the relay … connection refused` | The relay is not running. On the VPS: `hfog-tcp status`, then `sudo systemctl start hfog-tcp-relay` |
| `certificate mismatch` | The relay was reinstalled. Make a new token on the VPS |
| `invalid or revoked token` | Make a new token on the VPS and run `auth` again |
| `token already in use by connected PC` | Each PC needs its own token: `sudo hfog-tcp token --name pc2` |
| `port 80: already in use` | Another program uses that port on the VPS. Stop it, or change the tunnel's port |
| `✖ NAME not opened: port 888 is not allowed` | Only that tunnel is skipped. Use a port from 1024 up: run the `fix:` command shown in `hfog-tcp status` |
| `this machine is connected to a relay as an agent` | You ran `hfog-tcp token` on the home PC. Run it on the VPS instead |

## A relay is running on the home PC
If `hfog-tcp status` on your home PC shows a **Relay** section, a relay was set up there by mistake. Remove only the relay; the agent keeps working:

```bash
sudo hfog-tcp relay remove
```

## Website does not load

1. On the PC, check the site works locally: `curl http://127.0.0.1`
2. Check `hfog-tcp status` shows **connected**.
3. Check the DNS A record points at the VPS IP: `dig +short yoursite.com`
4. Check the tunnel port is allowed in the provider's control panel firewall.

## Still stuck?
Open an [issue](https://github.com/hostfog/hfog-tcp/issues/new/choose) with the output of `hfog-tcp status` and `hfog-tcp version`.
