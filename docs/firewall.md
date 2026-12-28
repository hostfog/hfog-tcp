# Firewall

[← Docs](README.md)

## On the VPS
The VPS must accept:

| Port | For |
|---|---|
| `7000/tcp` | Agents connecting to the relay |
| Your tunnel ports | e.g. `80`, `443`, `2222` |

### ufw (automatic)
If `ufw` is active, Hfog TCP manages it for you:
- `hfog-tcp token` opens `7000/tcp` on first run.
- When a PC connects, its tunnel ports are opened.
- When a tunnel is removed or a token is revoked, the ports Hfog TCP opened are closed.

Rules you added yourself are never changed.

### Cloud firewalls
Many VPS providers also have a firewall in their control panel. Hfog TCP cannot change it. Allow `7000/tcp` and your tunnel ports there.

## On your PC and router
Nothing to open. The PC only makes an outgoing connection to the relay.
