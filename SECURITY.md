# Security Policy

## Reporting a vulnerability

[Report a vulnerability privately on GitHub](https://github.com/gowave-labs/node/security/advisories/new).
Please keep the details out of public issues, discussions, and pull requests
until you and the maintainers have coordinated disclosure.

Include as much of the following as you can:

- The affected Gowave Node version, Xray core version, or commit SHA.
- The affected component, endpoint, or CLI command and any required
  environment variables or deployment mode (native systemd or s6).
- Steps to reproduce the issue with test data, what you expected, and what
  happened instead.
- The potential impact, including who could exploit the issue and whose traffic,
  configuration, or host access could be affected.

Redact secrets and personal data from requests, logs, and configs. In particular, remove
`SECRET_KEY`, TLS client certificates, private keys, and sensitive Xray configuration values.

## Supported versions

Security fixes target the [latest stable release](https://github.com/gowave-labs/node/releases/latest).
Backports to older releases are not guaranteed. If you found the issue in an
older version or a development build, please report it even if you cannot test
the latest release.

## Coordinated disclosure

Use the private report to discuss reproduction steps, possible fixes, and
disclosure timing with the maintainers. If you suspect active exploitation,
flag it at the top of the report.
