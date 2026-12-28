# Changelog

All notable changes to Hfog TCP. Versions follow [semantic versioning](https://semver.org).

## [1.0.0] - 2026-12-28

First release.

### Added
- One-line installer from GitHub Releases for the relay (VPS) and agent (PC)
- `token`, `tokens`, `revoke` on the relay; `auth`, `add`, `remove`, `list`, `logout` on the agent
- `status`, `logs`, `restart`, `uninstall` on both
- Tokens carry the relay address, a 192-bit secret and the relay certificate fingerprint
- TLS between relay and agent, pinned to the relay's certificate
- Start on boot and automatic reconnect
- Automatic `ufw` rules for tunnel ports
- One token per PC; a dead connection is replaced straight away
- Optional PROXY protocol v1 for real visitor IPs
- Packages for Linux amd64 and arm64 (.deb and plain binary)

[1.0.0]: https://github.com/hostfog/hfog-tcp/releases/tag/v1.0.0
