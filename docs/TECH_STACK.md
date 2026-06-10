# Wispguide Tech Stack

This document explains the public-safe technical stack behind Wispguide. It describes the engineering structure without exposing production secrets, private server details, raw user data, or internal credentials.

## 1. Product scope

Wispguide is a bilingual relationship-pattern assessment and paid deep-session web app.

| Area | Scope |
| --- | --- |
| Free product | Love Pattern assessment and personalized result pages |
| Account/save flow | Email/OTP flow for saving or returning to results |
| Paid product | Deep Session modules for deeper interpretation |
| Admin operations | Protected dashboard and API for reviewing operational data |
| Feedback | General feedback and paid-session feedback collection |
| Analytics | Sanitized attribution and reporting pipeline |
| Localization | English/Burmese interface and content system |

The product is designed as a public-facing web app with a separate private analytics workflow. Public production stays lightweight, while deeper reporting is handled outside the VPS.

## 2. Frontend stack

| Component | Technology / approach | Purpose |
| --- | --- | --- |
| UI framework | React | Builds the user-facing assessment, results, paid-session, and admin interfaces |
| Deployment | Cloudflare Pages | Hosts the static frontend with global edge delivery |
| Styling | Custom CSS | Supports the dark/glass visual style without depending on a large UI framework |
| Localization | Custom dictionary-based i18n | Provides English/Burmese text switching for product content |
| Product areas | Root website, public app, admin dashboard | Separates public information, user flows, and protected admin workflows conceptually |

Frontend responsibilities include rendering the assessment flow, localized copy, result pages, paid module screens, feedback forms, payment proof submission UI, and admin dashboard views.

## 3. Backend stack

| Component | Technology / approach | Purpose |
| --- | --- | --- |
| API style | Python REST-style API | Handles assessment saves, OTP, paid sessions, feedback, payment proof metadata, admin actions, and exports |
| Hosting | Ubuntu VPS | Runs the backend close to the production database |
| Reverse proxy | Nginx | Routes HTTPS traffic to backend services |
| TLS | Certbot / Let's Encrypt | Provides HTTPS certificates |
| Process management | systemd | Keeps backend services managed and restartable |

The backend is intentionally focused on product workflows and operational APIs. It does not perform heavy analytics processing on the public VPS.

## 4. Database design

| Database | Location / role | Data category |
| --- | --- | --- |
| SQLite | Public production VPS | Lightweight production records for app operations |
| PostgreSQL | Private Helios/Windows analytics machine | Warehouse and reporting data after sanitized import |

SQLite is used for the public production app because it is simple, file-based, and suitable for a lightweight VPS deployment. PostgreSQL is used privately for reporting because it is better suited for analytics queries, warehouse-style tables, and longer-running analysis.

Public GitHub documentation must not include database files, raw exports, or private warehouse data.

## 5. Localization system

Wispguide uses a custom English/Burmese dictionary-based i18n system.

| Requirement | Approach |
| --- | --- |
| Bilingual UI | Store interface strings in English/Burmese dictionaries |
| Product consistency | Keep assessment, result, paid module, and feedback copy aligned across languages |
| Lightweight implementation | Avoid unnecessary localization infrastructure while the product is still evolving |
| Reviewability | Make text keys and translations easy to audit |

This approach keeps localization understandable for the current product size while still allowing future migration to a larger i18n framework if needed.

## 6. Paid session system

Paid Deep Session modules extend the free Love Pattern assessment with deeper interpretation.

| Module | Purpose |
| --- | --- |
| Core Fear | Explains the underlying fear pattern that influences relationship behavior |
| Trigger Map | Maps situations that activate emotional or relational triggers |
| Partner Attraction | Explains repeated attraction patterns and compatibility signals |

The paid session system includes module access, payment proof upload flow, admin review support, and paid-session feedback collection. Public documentation should describe these workflows conceptually, not expose payment proof files or private user records.

## 7. Admin dashboard

The admin dashboard is a protected operational interface.

| Responsibility | Description |
| --- | --- |
| User/session review | Review assessment and paid-session activity through protected endpoints |
| Payment proof handling | Support operational review without publishing proof files |
| Feedback review | Review user feedback and paid-session feedback |
| Export generation | Produce sanitized exports for private sync/import |
| Access control | Keep admin UI/API protected from public access |

Admin endpoints should remain protected, and any admin tokens or credentials must stay outside Git.

## 8. Marketing attribution

Wispguide tracks attribution to understand which channels bring users into the assessment and paid-session flow.

| Principle | Implementation direction |
| --- | --- |
| Sanitize before reporting | Use cleaned attribution fields for exports and reporting |
| Avoid raw referrer storage | Do not store or publish raw referrer strings in public documentation or exports |
| Connect funnel stages | Analyze assessment starts, result views, saves, paid interest, proof uploads, and feedback |
| Keep private analysis private | Run deeper reports in the private PostgreSQL warehouse and Marketing Brain workflow |

Attribution exists to improve product learning and channel decisions, not to expose individual user browsing details.

## 9. Testing and quality checks

Current documentation-level checks should include:

| Check | Purpose |
| --- | --- |
| Markdown review | Confirm headings, links, and tables are readable |
| `git diff --check` | Catch whitespace and patch formatting issues |
| Secret review | Ensure public docs do not contain credentials, IP addresses, raw exports, or private files |
| Link review | Confirm documentation links resolve inside the repository |

Application-level checks can be added as the public repository grows to include runnable code or test fixtures.

## 10. Engineering decisions

| Decision | Reason |
| --- | --- |
| React frontend | Suitable for interactive assessment, result, payment, feedback, and admin screens |
| Cloudflare Pages frontend hosting | Keeps static frontend delivery fast and separate from backend operations |
| Python REST-style backend | Provides straightforward API development for product workflows |
| Ubuntu VPS backend hosting | Gives direct control over API, Nginx, TLS, process management, and SQLite |
| SQLite for production app | Keeps the public VPS simple and lightweight during public testing |
| PostgreSQL for private analytics | Supports heavier reporting away from production |
| Custom CSS | Allows a focused dark/glass UI without a heavy component framework |
| Custom dictionary i18n | Keeps English/Burmese support transparent and easy to edit |
| Sanitized exports | Separates production data collection from private analysis safely |

## 11. Future roadmap

Potential future improvements include:

- Add architecture diagrams with sanitized domain labels.
- Add API route documentation using placeholder endpoints only.
- Add frontend setup instructions if public-safe source code is included later.
- Add automated documentation linting.
- Add public-safe sample schemas with fake data only.
- Add CI checks for secret scanning and Markdown validation.
- Expand reporting documentation with sanitized example metrics.

## 12. What this project demonstrates

Wispguide demonstrates the ability to design, document, and operate a real product system with:

- bilingual frontend product UX;
- REST-style backend workflows;
- VPS operations with Nginx, HTTPS, and systemd;
- lightweight production database design;
- private warehouse/reporting separation;
- payment proof and admin review workflows;
- sanitized export practices;
- public-safe engineering documentation.
