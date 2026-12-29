# Security

## Report a suspected vulnerability

Do not publish credentials, private prompts, customer data, native logs, or a working exploit in a public issue.

Use GitHub's private vulnerability reporting if the repository offers a "Report a vulnerability" option on its Security page. This document does not claim that private reporting is enabled. If it is unavailable, open a public issue that asks for a private reporting channel without including sensitive details. Wait for that channel before sending details.

Provide a minimal synthetic reproduction. State the affected version, your operating system, and the Python, Hermes, and AGY versions involved.

If a credential was exposed, revoke or rotate it through the provider. Removing it from the current source does not remove it from history, forks, logs, or caches.

## Scope

This kit runs the AGY CLI as a local subprocess and uses your own native login. Review [docs/PRIVACY.md](docs/PRIVACY.md) for what the kit reads and sends. No security certification, support lifetime, or response-time guarantee is claimed.
