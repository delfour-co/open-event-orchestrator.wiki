# Roadmap

Open Event Orchestrator is developed in phases. Each phase delivers a complete, usable feature.

## Phases Overview

| Phase | Name | Status |
|-------|------|--------|
| 0 | Foundations | Complete |
| 1 | CFP | In Progress |
| 2 | Planning | Planned |
| 3 | Ticketing | Planned |
| 4 | CRM | Planned |
| 5 | API | Planned |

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

**Status:** In Progress

Complete CFP system for managing speaker submissions.

### Deliverables

- [x] CFP data model (Talk, Speaker, Category, Format)
- [ ] Speaker submission form
- [ ] Admin dashboard for proposals
- [ ] Review system (ratings, comments)
- [ ] Email notifications
- [ ] CFP configuration (dates, categories)

### Issues

See [Phase 1 Milestone](https://github.com/delfour-co/open-event-orchestrator/milestone/2)

---

## Phase 2 — Planning

**Status:** Planned

Schedule management with drag-and-drop interface.

### Deliverables

- [ ] Planning data model (Session, Room, Slot, Track)
- [ ] Drag-and-drop scheduler
- [ ] Room and track management
- [ ] Public schedule view
- [ ] Export (iCal, JSON)

### Issues

See [Phase 2 Milestone](https://github.com/delfour-co/open-event-orchestrator/milestone/3)

---

## Phase 3 — Ticketing

**Status:** Planned

Ticket sales, registrations, and check-in.

### Deliverables

- [ ] Ticketing data model (TicketType, Order, Participant)
- [ ] Ticket configuration
- [ ] Checkout flow
- [ ] Stripe integration
- [ ] QR code generation
- [ ] Check-in scanner
- [ ] Participant dashboard

### Issues

See [Phase 3 Milestone](https://github.com/delfour-co/open-event-orchestrator/milestone/4)

---

## Phase 4 — CRM

**Status:** Planned

Contact management, GDPR compliance, and emailing.

### Deliverables

- [ ] Unified contact model
- [ ] GDPR consent management
- [ ] Contact list and profiles
- [ ] Segmentation
- [ ] Email campaigns
- [ ] Import/Export

### Issues

See [Phase 4 Milestone](https://github.com/delfour-co/open-event-orchestrator/milestone/5)

---

## Phase 5 — API

**Status:** Planned

Public REST API for integrations.

### Deliverables

- [ ] REST API endpoints
- [ ] API key authentication
- [ ] OpenAPI documentation
- [ ] Embeddable widgets
- [ ] Outgoing webhooks

### Issues

See [Phase 5 Milestone](https://github.com/delfour-co/open-event-orchestrator/milestone/6)

---

## Contributing

Want to help? Check out the [Contributing Guide](https://github.com/delfour-co/open-event-orchestrator/blob/main/CONTRIBUTING.md) and pick an issue from the current milestone.
