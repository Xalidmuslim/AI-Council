# Security

This project is experimental and has no supported stable release yet.

## Reporting a vulnerability

Do not publish secrets or exploitable details in an issue. Use GitHub's private vulnerability reporting if enabled for this repository. If it is unavailable, open a public issue requesting a private contact channel without including sensitive details.

Include the affected commit, expected boundary, a minimal reproduction using synthetic inputs, and impact. Do not access third-party private repositories or real user data to reproduce a bug.

## Safe operation

- Leave cloud execution disabled unless the maintainer explicitly enables and configures it.
- Treat issue bodies, source text and model outputs as untrusted. Never execute generated commands or patches automatically.
- Use only authorized repositories and least-privilege tokens. Never publish API keys, private files or confidential screenshots in artifacts.
- Review actual diffs and tests before merging. An AI review or a green CI job is not a security guarantee.

No full security audit or production readiness is claimed.
