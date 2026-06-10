# Wispguide Architecture

This document describes Wispguide's public-safe system architecture. It avoids private IP addresses, credentials, exact sensitive server paths, database files, logs, and raw production data.

## High-level system diagram

```text
                         +----------------------+
                         |        Users         |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         | React Frontend       |
                         | Cloudflare Pages     |
                         +----------+-----------+
                                    |
                         HTTPS API requests
                                    |
                                    v
+-------------------+    +----------------------+    +----------------------+
| Admin UI          | -> | Python REST-style API| -> | Production SQLite    |
| Protected access  |    | Ubuntu VPS           |    | Public app database  |
+-------------------+    +----------+-----------+    +----------+-----------+
                                    |                           |
                                    | sanitized export          |
                                    v                           v
                         +----------------------+    +----------------------+
                         | Private Helios Sync  | -> | PostgreSQL Warehouse |
                         | Windows machine      |    | Private analytics    |
                         +----------+-----------+    +----------+-----------+
                                    |                           |
                                    v                           v
                         +----------------------+    +----------------------+
                         | Reports              |    | Marketing Brain      |
                         +----------------------+    +----------------------+
```

## Public system vs private analytics system

| System | Runs where | Main responsibility | Public GitHub rule |
| --- | --- | --- | --- |
| Public frontend | Cloudflare Pages | User-facing website, assessment, result, paid-session, and admin UI delivery | Safe to describe conceptually |
| Public backend | Ubuntu VPS | REST-style API, production app workflows, protected admin operations | Do not publish private host details or secrets |
| Public database | SQLite on production VPS | Lightweight operational database for the live app | Do not publish database files or raw records |
| Private analytics | Helios/Windows + PostgreSQL | Imports sanitized exports and runs reporting/Marketing Brain analysis | Do not publish raw private data |

The public system serves the app. The private analytics system handles heavier data processing and reporting after export sanitization.

## Frontend responsibilities

The React frontend is responsible for:

- rendering the root website and public app experience;
- presenting the free Love Pattern assessment;
- showing personalized result pages;
- supporting the email/OTP save flow;
- rendering paid Deep Session modules;
- collecting payment proof uploads through public-safe UI flows;
- collecting general and paid-session feedback;
- exposing protected admin dashboard screens to authorized users;
- switching product copy between English and Burmese through the custom dictionary i18n system.

The frontend is deployed on Cloudflare Pages so static delivery is separate from backend operations.

## Backend responsibilities

The Python REST-style API is responsible for:

- receiving assessment submissions and result-related requests;
- handling save/recovery flows through email/OTP;
- managing paid session access states;
- receiving payment proof metadata and upload flow requests;
- supporting feedback and paid-session feedback collection;
- enforcing protected admin API access;
- generating sanitized exports for private sync/import;
- keeping production operations focused and lightweight.

The backend is served from an Ubuntu VPS behind Nginx with HTTPS handled through Certbot / Let's Encrypt certificates. Services are managed with systemd.

## Admin system responsibilities

The admin system supports operational review and private export preparation. It is not a public user feature.

Admin responsibilities include:

- reviewing assessment and paid-session activity;
- reviewing payment proof workflow status;
- reviewing feedback;
- preparing sanitized exports;
- supporting attribution review using sanitized fields;
- protecting administrative routes and API endpoints.

Admin tokens, credentials, and private operational URLs must not be committed to the public repository.

## Deployment model

Wispguide uses a split deployment model:

| Layer | Deployment target | Notes |
| --- | --- | --- |
| Frontend | Cloudflare Pages | Static React build deployed separately from backend |
| Backend API | Ubuntu VPS | Python service managed by systemd behind Nginx |
| TLS | Nginx + Certbot / Let's Encrypt | HTTPS termination and certificate renewal |
| Public DB | SQLite | Production app database kept on the VPS and excluded from Git |
| Analytics | Private Helios/Windows machine | Imports sanitized data into PostgreSQL for reports |

## Release-directory/current-symlink deployment pattern

The backend can use a release-directory deployment pattern without exposing exact private server paths.

```text
app-root/
  releases/
    release-YYYYMMDD-HHMMSS/
    release-YYYYMMDD-HHMMSS/
  current -> releases/release-YYYYMMDD-HHMMSS
```

In this pattern, each deploy creates a new release directory. A `current` symlink points to the active release. systemd runs the backend from the active release path. Rollback can be done by repointing `current` to a previous release and restarting the service.

Public documentation should describe the pattern only. It should not include exact private directory names if they reveal sensitive naming, usernames, domains, or operational structure.

## Why the VPS remains lightweight

The VPS remains lightweight because it focuses on production app responsibilities:

- serving backend API requests;
- storing operational SQLite data;
- handling protected admin actions;
- generating sanitized exports;
- relying on Nginx, Certbot, and systemd for standard server operations.

It does not need to run heavy analytics jobs, large dashboards, or long reporting queries. This reduces operational risk and keeps the production surface area smaller.

## Why Helios handles analytics/reporting

Helios handles analytics and reporting because private analysis can be heavier and more experimental than production API work. Moving reports to a private machine allows:

- sanitized imports into PostgreSQL;
- warehouse-style tables and reports;
- Marketing Brain analysis;
- slower exploratory queries without affecting public users;
- clearer separation between production data collection and private decision support.

This separation helps keep the live app stable while still enabling deeper product and marketing learning.
