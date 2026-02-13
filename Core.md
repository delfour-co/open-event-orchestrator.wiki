# Core Module

The core module provides the foundational domain entities for the platform.

## Overview

All feature modules depend on these core entities:

- **Organization** — Top-level entity (company/community)
- **Event** — Recurring event series
- **Edition** — Specific instance/year of an event
- **TeamMember** — Staff and organizers

## Entity Hierarchy

```
Organization
├── Event (multiple per organization)
│   └── Edition (multiple per event)
│       └── TeamMember (multiple per edition)
│
└── Sponsor (sponsoring module)
```

## Entities

### Organization

Top-level entity representing a company or community.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `name` | string | Organization name (2-100 chars) |
| `slug` | string | URL-friendly identifier |
| `description` | string | Optional description |
| `logo` | URL | Organization logo |
| `website` | URL | Organization website |

### Event

Recurring event series within an organization.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `organizationId` | FK | Parent organization |
| `name` | string | Event name (2-100 chars) |
| `slug` | string | URL-friendly identifier |
| `description` | string | Event description |
| `logo` | URL | Event logo |
| `website` | URL | Event website |

### Edition

Specific instance/year of an event.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `eventId` | FK | Parent event |
| `name` | string | Edition name |
| `slug` | string | URL-friendly identifier |
| `year` | number | Year (2000-2100) |
| `startDate` | Date | Event start date |
| `endDate` | Date | Event end date |
| `venue` | string | Venue name |
| `city` | string | City |
| `country` | string | Country |
| `status` | enum | draft, published, archived |

### TeamMember

Staff, organizers, and volunteers for an edition.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Full name |
| `slug` | string | Auto-generated slug |
| `team` | string | Team category (Core Team, Volunteers, etc.) |
| `role` | string | Job title/role |
| `bio` | string | Biography |
| `photo` | file | Profile photo |
| `socials` | JSON | Array of social links |
| `displayOrder` | number | UI ordering |

**Social Links:**
- Twitter/X
- LinkedIn
- GitHub
- YouTube
- Instagram
- Mastodon
- Bluesky
- Website

## Admin Routes

| Route | Description |
|-------|-------------|
| `/admin` | Dashboard with Quick Setup button |
| `/admin/organizations` | Organization list |
| `/admin/organizations/[orgSlug]` | Organization settings |
| `/admin/events/[eventSlug]` | Event settings |
| `/admin/editions/[editionSlug]` | Edition settings |
| `/admin/editions/[editionSlug]/team` | Team members |

## Quick Setup Wizard

A streamlined wizard for creating Organization → Event → Edition in one flow.

### Features

- **Step 1**: Create or select existing organization
- **Step 2**: Create new event under the organization
- **Step 3**: Create edition with dates, venue, and city
- **Auto Slug**: Automatic slug generation from names
- **Validation**: Form validation at each step
- **Redirect**: Goes to edition settings on completion

### Access

Click the "Quick Setup" button on the `/admin` dashboard.

### Workflow

```
Dashboard → Click "Quick Setup"
         → Step 1: Organization (new or existing)
         → Step 2: Event (name, description)
         → Step 3: Edition (year, dates, venue)
         → Redirect to edition settings
```

## Integration

Other modules reference core entities:

| Module | Uses |
|--------|------|
| CFP | `editionId` for talks, speakers |
| Planning | `editionId` for rooms, sessions |
| Billing | `editionId` for ticket types, orders |
| Budget | `editionId` for budgets, transactions |
| CRM | `organizationId` for contacts |
| Sponsoring | `organizationId` for sponsors, `editionId` for packages |
