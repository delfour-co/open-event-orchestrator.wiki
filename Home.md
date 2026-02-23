# Open Event Orchestrator

Welcome to the Open Event Orchestrator wiki!

## What is OEO?

Open Event Orchestrator is an **all-in-one open-source platform** for managing conferences, meetups, and community events. It provides CFP management, scheduling, ticketing, CRM, budget tracking, sponsoring, and a public API — all unified in one place.

## Quick Links

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [Database Seeding](Database-Seeding)
- [API Reference](API-Reference)
- [Roadmap](Roadmap)

## Feature Documentation

| Module | Description |
|--------|-------------|
| [Core](Core) | Organization, Event, Edition, TeamMember, Quick Setup Wizard |
| [CFP](CFP) | Speaker submissions, reviews, notifications, agents |
| [Planning](Planning) | Schedule with rooms, tracks, sessions, drag & drop |
| [Billing](Billing) | Ticketing, Stripe + HelloAsso payments, invoices, QR check-in, scanner PWA, visual tickets |
| [Attendee App](Attendee-App) | Mobile PWA with schedule, favorites, speakers, ticket lookup, feedback |
| [CRM](CRM) | Contacts, segments, email campaigns |
| [Budget](Budget) | Expenses, quotes, invoices, reimbursements |
| [Sponsoring](Sponsoring) | Sponsors, packages, benefits, portal |
| [Reporting](Reporting) | Dashboards, KPIs, alerts, automated reports |
| [Settings](Settings) | SMTP, Stripe, Slack, Discord, integrations dashboard |
| [API Reference](API-Reference) | REST API, webhooks, widgets, event bus |

## Features

| Feature | Description | Status |
|---------|-------------|--------|
| **CFP** | Call for Papers with reviews, agents, and speaker portal | Complete |
| **Planning** | Schedule builder with rooms, tracks, drag & drop | Complete |
| **Ticketing** | Ticket sales, Stripe + HelloAsso payments, QR check-in | Complete |
| **Scanner PWA** | Offline-capable mobile scanner with sync | Complete |
| **Attendee PWA** | Mobile schedule with personal agenda and feedback | Complete |
| **Visual Tickets** | Customizable ticket design with PDF export | Complete |
| **CRM** | Contact management, segments, email campaigns | Complete |
| **Budget** | Expense tracking, quotes, invoices, reimbursements | Complete |
| **Journal** | Financial audit trail with export | Complete |
| **Sponsoring** | Sponsor packages, pipeline, portal | Complete |
| **Reporting** | Dashboards, alerts, automated reports | Complete |
| **Settings** | Integrations: SMTP, Stripe, Slack, Discord | Complete |
| **API** | REST API, webhooks, embeddable widgets | Complete |
| **Quick Setup** | Wizard to create Organization → Event → Edition | Complete |

## Current Version

**v1.0.5** — Payments & Invoice Compliance

- Payment provider abstraction layer (Stripe + HelloAsso + None)
- HelloAsso integration with OAuth2 token management
- Checkout abstraction with billing address and PO number
- PDF invoices and credit notes with French legal compliance
- VAT reverse charge for intracommunity sponsors
- Webhook idempotence and invoice PDF archival
- Legal documents editor (Markdown + live preview)
- Legal consent checkboxes on checkout pages
- REST API with Bearer token authentication
- API key management (create, revoke, permissions)
- OpenAPI 3.1 documentation at `/api/docs`
- Outgoing webhooks with HMAC signing
- Embeddable widgets (schedule, speakers, tickets)
- Check-in Control Tower for field staff monitoring
- Offline-capable scanner PWA with background sync
- Attendee mobile PWA with favorites and feedback
- Visual ticket customization with PDF export
- Discord integration for notifications
- Quick Setup Wizard for fast event creation
- Reporting dashboards with alerts and automated reports

See the [Roadmap](Roadmap) for detailed phase information.

## Tech Stack

- **Frontend**: SvelteKit + TypeScript + Tailwind CSS
- **UI Components**: shadcn-svelte (Bits UI)
- **Backend**: PocketBase (SQLite)
- **Payments**: Stripe + HelloAsso (via provider abstraction)
- **Email**: Nodemailer (SMTP)
- **Notifications**: Slack, Discord
- **Testing**: Vitest + Playwright
- **CI/CD**: GitHub Actions

## Getting Help

- [GitHub Issues](https://github.com/delfour-co/open-event-orchestrator/issues) — Bug reports and feature requests
- [GitHub Discussions](https://github.com/delfour-co/open-event-orchestrator/discussions) — Questions and community chat
