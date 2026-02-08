# Open Event Orchestrator

Welcome to the Open Event Orchestrator wiki!

## What is OEO?

Open Event Orchestrator is an **all-in-one open-source platform** for managing conferences, meetups, and community events. It provides CFP management, scheduling, ticketing, CRM, budget tracking, sponsoring, and a public API — all unified in one place.

## Quick Links

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [API Reference](API-Reference)
- [Roadmap](Roadmap)

## Feature Documentation

| Module | Description |
|--------|-------------|
| [Core](Core) | Organization, Event, Edition, TeamMember entities |
| [CFP](CFP) | Speaker submissions, reviews, notifications |
| [Planning](Planning) | Schedule with rooms, tracks, sessions |
| [Billing](Billing) | Ticketing, Stripe payments, QR check-in |
| [CRM](CRM) | Contacts, segments, email campaigns |
| [Budget](Budget) | Expenses, quotes, invoices, reimbursements |
| [Sponsoring](Sponsoring) | Sponsors, packages, benefits, portal |
| [API Reference](API-Reference) | REST API, webhooks, widgets |

## Features

| Feature | Description | Status |
|---------|-------------|--------|
| **CFP** | Call for Papers with reviews and speaker portal | Complete |
| **Planning** | Schedule builder with rooms, tracks, and sessions | Complete |
| **Ticketing** | Ticket sales, Stripe payments, QR check-in | Complete |
| **CRM** | Contact management, segments, email campaigns | Complete |
| **Budget** | Expense tracking, quotes, invoices, reimbursements | Complete |
| **Journal** | Financial audit trail with export | Complete |
| **Sponsoring** | Sponsor packages, pipeline, portal | Complete |
| **API** | REST API, webhooks, embeddable widgets | Complete |

## Current Version

**v0.9.0** — Public API

- REST API with Bearer token authentication
- API key management (create, revoke, permissions)
- OpenAPI 3.1 documentation at `/api/docs`
- Postman collection export
- Outgoing webhooks with HMAC signing
- Embeddable widgets (schedule, speakers, tickets)

See the [Roadmap](Roadmap) for detailed phase information.

## Tech Stack

- **Frontend**: SvelteKit + TypeScript + Tailwind CSS
- **UI Components**: shadcn-svelte (Bits UI)
- **Backend**: PocketBase (SQLite)
- **Payments**: Stripe
- **Email**: Nodemailer (SMTP)
- **Testing**: Vitest + Playwright (467 E2E tests, 98% coverage)
- **CI/CD**: GitHub Actions

## Getting Help

- [GitHub Issues](https://github.com/delfour-co/open-event-orchestrator/issues) — Bug reports and feature requests
- [GitHub Discussions](https://github.com/delfour-co/open-event-orchestrator/discussions) — Questions and community chat
