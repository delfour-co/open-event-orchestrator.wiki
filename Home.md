# Open Event Orchestrator

Welcome to the Open Event Orchestrator wiki!

## What is OEO?

Open Event Orchestrator is an **all-in-one open-source platform** for managing conferences, meetups, and community events. It provides CFP management, scheduling, ticketing, CRM, and budget tracking — all unified in one place.

## Quick Links

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
- [API Reference](API-Reference)
- [Roadmap](Roadmap)

## Feature Documentation

- [CFP (Call for Papers)](CFP) — Speaker submissions, reviews, notifications

## Features

| Feature | Description | Status |
|---------|-------------|--------|
| **CFP** | Call for Papers with reviews and speaker portal | Complete |
| **Planning** | Schedule builder with rooms, tracks, and sessions | Complete |
| **Ticketing** | Ticket sales, Stripe payments, QR check-in | Complete |
| **CRM** | Contact management, segments, email campaigns | Complete |
| **Budget** | Expense tracking, quotes, invoices, reimbursements | Complete |
| **Journal** | Financial audit trail with export | Complete |
| **Sponsoring** | Sponsor packages and benefits | Planned |
| **API** | REST API for integrations | Planned |

## Current Version

**v0.7.0** — Financial Journal

- Automatic logging of all financial operations
- Journal viewer with filters and search
- Export to CSV and PDF

## Tech Stack

- **Frontend**: SvelteKit + TypeScript + Tailwind CSS
- **Backend**: PocketBase (SQLite)
- **Testing**: Vitest + Playwright
- **CI/CD**: GitHub Actions

## Getting Help

- [GitHub Issues](https://github.com/delfour-co/open-event-orchestrator/issues) — Bug reports and feature requests
- [GitHub Discussions](https://github.com/delfour-co/open-event-orchestrator/discussions) — Questions and community chat
