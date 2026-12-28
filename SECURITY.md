# Security

## Reporting a problem
Please **do not** open a public issue for security problems.

Email **support@hostfog.io** with:
- what you found and how to reproduce it,
- the version (`hfog-tcp version`),
- any logs or proof of concept.

We reply within 3 working days and keep you updated until it is fixed.

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |

## How Hfog TCP protects you
- All relay–agent traffic is encrypted with TLS 1.2 or newer.
- Each token contains the relay's certificate fingerprint, so an agent only talks to that exact relay.
- The relay stores only a SHA-256 hash of each token secret.
- Revoked tokens are disconnected within seconds.
- Release files are published with SHA-256 checksums, checked by the installer.
