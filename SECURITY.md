# Security Policy

## Supported release

The current recommended version is **Alpagu v0.9.10**. Users of older builds should upgrade using the [official installer](https://github.com/kerem12916-bot/alpagu/releases/tag/v0.9.10) and [migration guide](https://kerem12916-bot.github.io/alpagu/migration.html).

## Reporting an issue

Please do not post private documents, real patient or customer records, credentials, or exploit details in a public issue. If you discover a potential vulnerability, use the repository's [Security tab](https://github.com/kerem12916-bot/alpagu/security) and its private reporting option if available. If private reporting is not available, open a general support issue without sensitive technical details and request a private contact method.

Include the affected version, Windows version, a high-level explanation, and a sanitized reproduction where possible. Use synthetic or redacted sample documents.

## Package integrity

Alpagu publishes SHA-256 checksums and Ed25519 package signatures. The installer in v0.9.10 is not Authenticode-signed. The [download verification guide](docs/download-verification.md) explains the difference and how to check the packages.

Only download through the [official repository](https://github.com/kerem12916-bot/alpagu) or [product website](https://kerem12916-bot.github.io/alpagu/). Do not disable updater signature verification.
