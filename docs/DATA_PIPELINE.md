# Wispguide Data Pipeline

This document explains Wispguide's public-safe data pipeline from production collection to private reporting. It intentionally avoids raw user data, database files, payment proof files, logs, private exports, IP addresses, and secrets.

## Pipeline overview

```text
Public app events and submissions
  -> Production SQLite database on VPS
  -> Sanitized admin export
  -> Private Helios sync/import
  -> PostgreSQL warehouse
  -> Reports
  -> Marketing Brain analysis
```

Raw private data is not intended for public GitHub. Public documentation should explain the pipeline design, not publish the pipeline outputs.

## Public data collection layer

The public app collects product data needed to operate Wispguide, including:

- Love Pattern assessment submissions;
- personalized result access state;
- email/OTP save flow state;
- paid Deep Session access state;
- payment proof workflow metadata;
- general feedback;
- paid-session feedback;
- sanitized marketing attribution fields.

Collection should be limited to product needs and should avoid publishing private user information.

## SQLite production database role

SQLite is the production database for the public VPS application.

| Role | Description |
| --- | --- |
| Operational storage | Stores app records needed by the live product |
| Lightweight deployment | Keeps public VPS operations simple |
| Export source | Provides source records for sanitized admin exports |
| Git exclusion | SQLite files must not be committed to GitHub |

The production SQLite database is a runtime artifact, not documentation or source code.

## Sanitized export layer

The sanitized export layer prepares data for private sync/import while reducing exposure risk.

Sanitized exports should:

- remove secrets and operational credentials;
- avoid raw referrer storage;
- avoid payment proof file contents;
- avoid raw logs;
- avoid unnecessary personal data;
- normalize attribution fields for reporting;
- include only fields needed for private analysis and operational review.

Exports are private artifacts and should not be committed to the public repository.

## Private Helios sync/import layer

The private Helios/Windows machine receives sanitized exports and imports them into the private analytics environment.

Responsibilities include:

- receiving or syncing sanitized export files;
- validating export structure;
- importing records into PostgreSQL;
- keeping private data outside the public repository;
- supporting repeatable reporting workflows.

This layer exists so analytics work does not run directly on the production VPS.

## PostgreSQL warehouse layer

PostgreSQL is used as the private analytics warehouse.

| Warehouse responsibility | Purpose |
| --- | --- |
| Structured imports | Store sanitized records in queryable tables |
| Reporting queries | Support funnel, attribution, feedback, and paid-session analysis |
| Historical analysis | Track changes and trends over time |
| Private access | Keep analytics records away from public GitHub |

The warehouse is private and should not be represented in GitHub with real exports, dumps, or user records.

## Reporting layer

The reporting layer turns sanitized warehouse data into practical product views, such as:

- assessment completion trends;
- result page engagement;
- save flow conversion;
- paid module interest;
- payment proof flow status;
- feedback themes;
- paid-session feedback outcomes;
- sanitized attribution performance.

Reports should use sanitized and aggregated data where possible.

## Marketing Brain layer

The Marketing Brain layer uses sanitized reporting outputs to support marketing and product decisions.

It can help analyze:

- which channels bring users into the assessment;
- where users drop off before paid sessions;
- which result patterns correlate with paid interest;
- which content or channel experiments deserve more attention;
- how Burmese and English audiences behave differently at an aggregate level.

Marketing Brain work should not require raw referrers, raw logs, payment proof files, or public exposure of private user records.

## Attribution data safety

Attribution data is sanitized and avoids raw referrer storage. Public documentation can mention attribution concepts, but should not publish:

- raw referrer URLs;
- private campaign records containing personal data;
- user-level browsing history;
- logs containing IP addresses or sensitive request metadata.

The reporting goal is to understand channel performance and funnel behavior without exposing private browsing details.

## Public GitHub boundary

The following data artifacts are not intended for public GitHub:

- SQLite database files;
- PostgreSQL dumps;
- user exports;
- payment proof files;
- private reports with user-level data;
- raw logs;
- raw referrers;
- environment files;
- operational credentials.

Only public-safe documentation, sanitized examples, and fake sample data should be considered for publication.
