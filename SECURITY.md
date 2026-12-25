# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Ark, please report it responsibly.

**Do not open a public issue.** Instead, email the maintainer directly or use GitHub's private vulnerability reporting feature.

### What to Include

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

### Response Timeline

- Acknowledgement within 48 hours
- Assessment and plan within 7 days
- Fix and disclosure within 30 days (or sooner)

## Security Design

Ark is designed with security as a primary concern:

- **Plan-based execution**: Ark generates `InstallPlan` instructions but does not execute them directly. Execution requires privilege escalation through `shakti`.
- **SHA-256 integrity verification**: Every installed package is tracked with checksums. The `PackageDb` can detect tampering, corruption, and missing files.
- **Setuid programs need a trusted signature**: a package with a setuid or setgid file is refused unless its signer is in `/etc/agnos/ark/trusted_keys` or the administrator passes `--allow-setuid`, and ark names every such file it installs. ark writes each file as a new one, so no package can inherit a setuid bit that was already there ([ADR 0004](docs/adr/0004-file-modes-and-setuid.md)).
- **Marketplace packages need a trusted signature**, whether ark downloads them or finds them in its cache. A download is checked before it enters the cache, and a package must have the name and version that were asked for. A marketplace cannot call an older version "the latest" to replace a newer installed one ([ADR 0005](docs/adr/0005-package-cache-trust.md)).
- **Transactional operations**: ark records its installs, upgrades and removals in a transaction log, and checks a `.ark` whole before it writes a file from it. If an install fails after that, ark removes the files it has written, but a file that was there before and that it had replaced does not come back. An upgrade that fails part of the way leaves the package without its files, because ark removes the old version's first.
- **Dependency resolution delegation**: Ark delegates all dependency resolution to `nous`, avoiding reimplementation bugs.
- **Source verification**: Packages are tracked by source (system, marketplace, flutter) with source-specific trust policies.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.5.x   | Yes       |
| < 1.5   | No        |
