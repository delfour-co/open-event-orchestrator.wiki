# Roadmap

Open Event Orchestrator is developed in phases. Each phase delivers a complete, usable feature.

## Phases Overview

| Phase | Name | Status |
|-------|------|--------|
| 0 | Foundations | Complete |
| 1 | CFP | Complete |
| 2 | Planning | Complete |
| 3 | Ticketing | Complete |
| 4 | CRM | Complete |
| 5 | Budget & Finance | Complete |
| 6 | Financial Journal | Complete |
| 7 | Sponsoring | Complete |
| 8 | API | Complete |
| 8.5 | Payments & Invoice Compliance (v1.0.5) | Complete |
| 9 | CRM & Emails v2 | Planned |

---

## Phase 0 — Foundations

**Status:** Complete

Setup the technical foundation for the project.

### Deliverables

- [x] SvelteKit project setup
- [x] PocketBase integration
- [x] Docker Compose (dev + prod)
- [x] Core data model (Organization, Event, Edition)
- [x] Authentication (login, register, logout)
- [x] Admin layout with sidebar
- [x] Theme toggle (light/dark)
- [x] Git hooks (commitlint, lint-staged)
- [x] CI/CD with GitHub Actions
- [x] Base UI components (Button, Input, Card)

---

## Phase 1 — CFP (Call for Papers)

**Status:** Complete

Complete CFP system for managing speaker submissions.

### Deliverables

- [x] CFP data model (Talk, Speaker, Category, Format)
- [x] Speaker submission form
- [x] Admin dashboard for proposals
- [x] Review system (ratings, comments)
- [x] Email notifications
- [x] CFP configuration (dates, categories)
- [x] Speaker portal with token-based auth

---

## Phase 2 — Planning

**Status:** Complete

Schedule management with room and track support.

### Deliverables

- [x] Planning data model (Session, Room, Slot, Track)
- [x] Room and track management with equipment
- [x] Slot management with overlap prevention
- [x] Session creation from accepted talks
- [x] Staff assignments to rooms
- [x] Schedule view by room and track
- [x] Public schedule view
- [x] Export (iCal, JSON, PDF)

---

## Phase 3 — Ticketing

**Status:** Complete

Ticket sales, registrations, and check-in.

### Deliverables

- [x] Ticketing data model (TicketType, Order, Participant)
- [x] Ticket type configuration
- [x] Checkout flow with attendee forms
- [x] Stripe integration for paid tickets
- [x] QR code ticket generation
- [x] Check-in scanner
- [x] Participant dashboard with stats
- [x] Order management (cancel, refund)
- [x] Email notifications

---

## Phase 4 — CRM

**Status:** Complete

Contact management, GDPR compliance, and email campaigns.

### Deliverables

- [x] Unified contact model scoped per event
- [x] Auto-sync from CFP speakers and Billing attendees
- [x] CSV import with merge/skip/overwrite
- [x] CSV export with field selection
- [x] Dynamic segments with rules
- [x] Email campaigns (create, edit, send, schedule)
- [x] Email templates with variables
- [x] GDPR consent management
- [x] One-click unsubscribe

---

## Phase 5 — Budget & Finance

**Status:** Complete

Budget tracking, quotes, invoices, and speaker reimbursements.

### Deliverables

- [x] Budget model per edition (categories, transactions)
- [x] Budget dashboard with stats and visualization
- [x] Category management with planned amounts
- [x] Transaction tracking (expense/income, status)
- [x] Quotes management with line items
- [x] Quote workflow (draft → sent → accepted/rejected)
- [x] Convert quote to transaction
- [x] Invoice file attachments
- [x] Speaker reimbursement portal
- [x] Reimbursement review workflow (approve/reject/mark paid)
- [x] CSV export for accounting

---

## Phase 6 — Financial Journal

**Status:** Complete (v0.7.0)

Audit trail for all financial operations.

### Deliverables

- [x] Financial audit log model (immutable)
- [x] Automatic logging of all financial operations
- [x] Journal viewer with filters and search
- [x] Detail dialog with old/new values
- [x] Export journal to CSV and PDF

### Logged Operations

- Transactions: create, update, delete, status_change
- Quotes: create, update, send, accept, reject, convert
- Invoices: create, delete
- Reimbursements: submit, approve, reject, mark_paid
- Categories: create, update, delete
- Budget: create, update, status_change

---

## Phase 7 — Sponsoring

**Status:** Complete (v0.8.0)

Sponsor management, packages, and portal.

### Deliverables

- [x] Sponsor model (sponsors, packages, edition_sponsors)
- [x] Sponsor dashboard with pipeline view
- [x] Sponsoring packages with tiers and benefits
- [x] Sponsor status workflow (prospect → confirmed)
- [x] Public sponsors page (grouped by tier)
- [x] Sponsor portal with token-based access
- [x] Team members management per edition
- [x] E2E tests (445 tests passing)

### Pipeline Statuses

- `prospect` — Potential sponsor identified
- `contacted` — Initial contact made
- `negotiating` — Discussing package/terms
- `confirmed` — Agreement signed
- `declined` — Sponsor declined
- `cancelled` — Agreement cancelled

---

## Phase 8 — API

**Status:** Complete (v0.9.0)

Public REST API for integrations, webhooks, and embeddable widgets.

### Deliverables

- [x] REST API endpoints (organizations, events, editions, speakers, sessions, schedule)
- [x] API key authentication with Bearer tokens
- [x] Scoped permissions (organization, event, edition level)
- [x] Rate limiting (configurable per key)
- [x] OpenAPI 3.1 documentation at `/api/docs`
- [x] Postman collection export at `/api/v1/postman.json`
- [x] Outgoing webhooks with HMAC-SHA256 signing
- [x] Webhook delivery tracking and retry
- [x] Embeddable widgets (schedule, speakers, tickets)
- [x] Admin UI for API keys and webhooks
- [x] E2E tests (467 tests passing)

### API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1` | API information |
| `GET /api/v1/organizations` | List organizations |
| `GET /api/v1/events` | List events |
| `GET /api/v1/editions` | List editions |
| `GET /api/v1/editions/{id}/speakers` | Edition speakers |
| `GET /api/v1/editions/{id}/sessions` | Edition sessions |
| `GET /api/v1/editions/{id}/schedule` | Full schedule |
| `GET /api/v1/editions/{id}/ticket-types` | Ticket types |
| `GET /api/v1/editions/{id}/sponsors` | Sponsors |

### Webhook Events

- `talk.submitted` — New CFP submission
- `talk.accepted` — Talk accepted
- `talk.rejected` — Talk rejected
- `order.created` — New order created
- `order.completed` — Order completed
- `order.refunded` — Order refunded
- `ticket.checked_in` — Ticket checked in
- `sponsor.confirmed` — Sponsor confirmed

---

## v1.0.5 — Payments & Invoice Compliance

**Status:** Complete

Payment provider abstraction, HelloAsso integration, French-compliant invoicing, and legal documents editor.

### Deliverables

- [x] Payment provider abstraction layer (Stripe, HelloAsso, None)
- [x] HelloAsso integration with OAuth2 token lifecycle
- [x] Checkout abstraction with billing address and PO number
- [x] PDF invoices with French legal mandatory mentions (SIRET, TVA, RCS)
- [x] PDF credit notes referencing original invoice
- [x] VAT reverse charge for intracommunity sponsors
- [x] Sequential invoice numbering (F-YYYY-NNNNNN, SPO-YYYYMMDD-XXXXXX)
- [x] Webhook idempotence (processed_payment_events collection)
- [x] Invoice PDF archival in PocketBase
- [x] Legal documents editor (Markdown + live preview)
- [x] Template generation with organization data
- [x] Legal consent checkboxes on ticket and sponsor checkout
- [x] E2E payment flow tests
- [x] Payment integration documentation

---

## Phase 9 — CRM & Emails v2

**Status:** Planned

Enhanced email and CRM capabilities.

### Deliverables

- [ ] Advanced email templates with visual editor
- [ ] Email automation workflows
- [ ] A/B testing for campaigns
- [ ] Enhanced analytics and reporting
- [ ] Slack/Discord integration
- [ ] Event bus for internal events

---

## Contributing

Want to help? Check out the [Contributing Guide](https://github.com/delfour-co/open-event-orchestrator/blob/main/CONTRIBUTING.md) and pick an issue from the current milestone.
