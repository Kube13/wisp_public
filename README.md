<<<<<<< ours
# wisp_public
wisp info explained here 
=======
# Wispguide

Wispguide is a bilingual relationship-pattern assessment and paid deep-session web application. The product helps users complete a free Love Pattern assessment, view personalized results, save access through an email/OTP flow, and optionally continue into paid Deep Session modules.

This repository is a **public-safe engineering overview** of the Wispguide website and supporting systems. It is written for developers, recruiters, and technical reviewers who want to understand the product architecture without exposing private production details.

## Public-safe documentation scope

This documentation intentionally avoids publishing sensitive operational data. It does not include production secrets, private IP addresses, environment values, database files, raw user exports, payment proof files, logs, or private analytics data.

The goal is to describe the engineering decisions and system boundaries clearly while keeping the production environment secure.

## High-level architecture summary

Wispguide is split into a lightweight public production system and a private analytics/reporting system.

```text
Users
  |
  v
React frontend on Cloudflare Pages
  |
  v
Python REST-style API on Ubuntu VPS
  |
  v
Public production SQLite database
  |
  v
Sanitized admin export
  |
  v
Private Helios/Windows sync + PostgreSQL warehouse
  |
  v
Reports and Marketing Brain analysis
```

The public system focuses on serving the user-facing application, paid session flows, protected admin operations, and safe data collection. The private analytics system handles heavier reporting work away from the VPS so the production server remains small, focused, and easier to secure.

## Product features documented

- Free Love Pattern assessment
- Personalized result pages
- Email/OTP save flow
- Paid Deep Session modules
- Payment proof upload flow
- Protected admin dashboard
- Feedback collection
- Paid session feedback
- Marketing attribution tracking
- Sanitized exports
- Private warehouse/reporting pipeline
- English/Burmese localization

## Documentation

- [Tech stack](docs/TECH_STACK.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Data pipeline](docs/DATA_PIPELINE.md)
- [Privacy and security](docs/PRIVACY_AND_SECURITY.md)

## What this project demonstrates

Wispguide demonstrates practical full-stack product engineering across several areas:

- Building a bilingual React product with custom English/Burmese localization.
- Designing REST-style backend APIs in Python for assessment, user save, payment proof, feedback, and admin workflows.
- Operating a lightweight public production system on an Ubuntu VPS with Nginx, HTTPS, and systemd.
- Using SQLite intentionally for the public app while moving heavier analytics into a private PostgreSQL warehouse.
- Separating public production responsibilities from private reporting and marketing analysis.
- Designing sanitized export flows so public GitHub documentation can discuss architecture without exposing private data.
- Maintaining a portfolio-ready documentation set that explains engineering tradeoffs clearly.

## Current stage

Wispguide is currently in **public testing and data-collection mode**. The focus is on validating the assessment experience, paid session flow, feedback loops, attribution tracking, admin workflow, and private reporting pipeline while keeping public documentation safe and reviewable.
>>>>>>> theirs
