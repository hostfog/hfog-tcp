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
- A tunnel the relay can't open is skipped on its own; the other tunnels keep working, and `status` shows the reason with the exact fix
- `add` warns when a public port below 1024 (other than 80/443) is likely to be refused, and suggests a high port
- `token` refuses to run on a machine that is already an agent (home PC) unless `--force` is given
- `relay remove` removes only the relay from a machine, keeping any agent
- `doctor` checks the relay or agent setup and prints a fix for each problem
- Built-in help for every command (`hfog-tcp add --help`) with examples, and typo suggestions
- Step-by-step progress for `auth` and `token`
- `auth` without a token asks for it in a hidden field and checks each paste
- `--json` output for `status`, `tokens` and `list`
- Tab completion for bash, zsh and fish, and a `man hfog-tcp` page, installed with the package
- Packages for Linux amd64 and arm64 (.deb and plain binary)

[1.0.0]: https://github.com/hostfog/hfog-tcp/releases/tag/v1.0.0
