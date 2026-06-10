# Wispguide Privacy and Security

This document defines the public-safe documentation and repository policy for Wispguide. It is written to help keep GitHub portfolio materials useful without exposing private production details.

## Public repo safety policy

The public repository may include:

- product and architecture documentation;
- sanitized diagrams;
- fake examples;
- public-safe setup notes;
- high-level engineering decisions;
- security practices described conceptually.

The public repository must not include:

- `.env` values or `production.env` files;
- admin tokens;
- API keys;
- SMTP credentials;
- Cloudflare credentials;
- VPS IP addresses;
- SSH private keys;
- raw database files;
- SQLite files;
- user exports;
- payment proof files;
- private logs;
- raw referrers;
- personal emails except generic placeholders;
- real user data.

## Secrets not committed

Secrets must stay outside Git. Use environment files or secret managers on the relevant deployment targets, and keep public documentation limited to placeholder names.

Safe placeholder examples:

```text
API_BASE_URL=https://api.example.com
ADMIN_EMAIL=admin@example.com
SMTP_HOST=smtp.example.com
```

Unsafe examples include real tokens, real credentials, private IP addresses, private hostnames, or real user emails.

## Environment files ignored

Environment and runtime files should be ignored by Git. The repository `.gitignore` includes patterns for environment files, database files, logs, exports, backups, payment proof files, data folders, SSH keys, build outputs, and Python/Node dependency artifacts.

## Admin endpoints protected

Admin UI and API routes should require protected access. The public documentation may describe admin responsibilities, but must not publish:

- admin route secrets;
- bearer tokens;
- session cookies;
- private dashboard URLs containing sensitive names;
- screenshots containing real user data.

## HTTPS via Nginx and Let's Encrypt

The backend is served behind Nginx with HTTPS provided through Certbot / Let's Encrypt. Public documentation can describe this deployment model conceptually without exposing private server paths, IP addresses, certificate contents, or account credentials.

## SSH access policy

The VPS should be managed using SSH key-only access.

Recommended posture:

- SSH key-only login enabled;
- root SSH login disabled;
- password SSH login disabled;
- private keys never committed;
- public keys only shared where operationally necessary.

## Server hardening concepts

The production VPS should use standard hardening concepts such as:

- firewall rules that expose only required services;
- fail2ban or similar abuse protection;
- unattended security upgrades where appropriate;
- least-privilege service users;
- systemd service isolation where practical;
- regular review of logs without publishing private log files.

These are operational practices, not files that should be copied into public GitHub with private values.

## Sanitized exports

Sanitized exports are the bridge between public production data collection and private analytics.

Sanitized exports should avoid:

- secrets;
- raw referrers;
- unnecessary personal data;
- payment proof file contents;
- raw logs;
- fields that directly expose private operational details.

Exports are still private artifacts unless they are explicitly converted into fake or fully anonymized examples.

## No raw referrer storage

Attribution tracking should avoid raw referrer storage. The safer pattern is to store normalized or categorized attribution fields that support reporting without preserving sensitive browsing URLs.

Examples of safer attribution fields include generic source, medium, campaign label, landing page category, or sanitized channel grouping.

## No public database files

Database files and dumps must not be committed. This includes:

- `*.sqlite`;
- `*.sqlite3`;
- `*.db`;
- PostgreSQL dumps;
- export files containing real records;
- warehouse extracts.

Documentation should use fake schemas or fake records only if examples are needed.

## GitHub publication checklist

Before publishing or pushing documentation, review the repository for:

- [ ] No `.env` or `production.env` files.
- [ ] No API keys, admin tokens, SMTP credentials, or Cloudflare credentials.
- [ ] No VPS IP addresses or private hostnames.
- [ ] No SSH keys or certificate private keys.
- [ ] No SQLite files, database dumps, or warehouse exports.
- [ ] No payment proof files.
- [ ] No private logs.
- [ ] No raw referrers.
- [ ] No real user data or personal emails.
- [ ] Documentation links work.
- [ ] `git diff --check` passes.
