# Sponsoring Module

The sponsoring module manages sponsors, packages, and the sponsor pipeline.

## Overview

- **Sponsors** — Company profiles at organization level
- **Packages** — Sponsorship tiers with benefits
- **Edition Sponsors** — Links sponsors to editions
- **Pipeline** — Status workflow (prospect → confirmed)
- **Public Page** — Sponsor display grouped by tier
- **Sponsor Portal** — Self-service for sponsors

## Entities

### Sponsor

Company profile (organization-scoped, reusable across editions).

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `organizationId` | FK | Parent organization |
| `name` | string | Company name |
| `logo` | file | Company logo |
| `website` | URL | Company website |
| `description` | string | Company description |
| `contactName` | string | Primary contact name |
| `contactEmail` | string | Contact email |
| `contactPhone` | string | Contact phone |
| `notes` | string | Internal notes |

### SponsorPackage

Sponsorship tier for an edition.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Package name (Gold, Silver, etc.) |
| `tier` | number | Display order (1 = highest) |
| `price` | number | Package price |
| `currency` | enum | EUR, USD, GBP |
| `maxSponsors` | number | Limit per tier (null = unlimited) |
| `description` | string | Package description |
| `benefits` | JSON | Array of benefits |
| `isActive` | boolean | Available for sale |

**Benefits Structure:**
```json
[
  { "name": "Logo on website", "included": true },
  { "name": "Booth at venue", "included": true },
  { "name": "Speaking slot", "included": false }
]
```

**Default Benefits:**
- Logo on website
- Logo on printed materials
- Social media mention
- Booth at venue
- Speaking slot
- Attendee list access
- VIP dinner invitation
- Free tickets

### EditionSponsor

Links a sponsor to an edition with status.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Edition |
| `sponsorId` | FK | Sponsor |
| `packageId` | FK | Selected package |
| `status` | enum | Pipeline status |
| `confirmedAt` | Date | Confirmation date |
| `paidAt` | Date | Payment date |
| `amount` | number | Actual amount (may differ from package) |
| `notes` | string | Internal notes |

### SponsorToken

Portal access token.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionSponsorId` | FK | Edition sponsor |
| `token` | string | Access token |
| `expiresAt` | Date | Token expiry |
| `lastUsedAt` | Date | Last access |

## Pipeline Statuses

| Status | Description |
|--------|-------------|
| `prospect` | Potential sponsor identified |
| `contacted` | Initial contact made |
| `negotiating` | Discussing terms |
| `confirmed` | Agreement signed |
| `declined` | Sponsor declined |
| `cancelled` | Agreement cancelled |

**Status Flow:**
```
prospect → contacted → negotiating → confirmed
                           ↓
                       declined

confirmed → cancelled
```

## Routes

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/sponsoring` | Edition selector |
| `/admin/sponsoring/[editionSlug]` | Dashboard with pipeline |
| `/admin/sponsoring/[editionSlug]/packages` | Package configuration |
| `/admin/sponsoring/[editionSlug]/sponsors` | Sponsor list |

### Public Routes

| Route | Description |
|-------|-------------|
| `/sponsors/[editionSlug]` | Public sponsor page |

### Sponsor Portal

| Route | Description |
|-------|-------------|
| `/sponsor/[editionSlug]?token=xxx` | Portal entry |
| `/sponsor/[editionSlug]/portal` | Sponsor self-service |

## Dashboard

### Stats Cards

- **Total Sponsors** — All pipeline entries
- **Confirmed** — Status = confirmed
- **Revenue** — Sum of confirmed amounts
- **Pipeline Value** — Potential revenue

### Views

1. **Pipeline View** — Kanban by status
2. **Table View** — Sortable list

### Sponsor Detail

- Company info
- Package selection
- Status management
- Amount override
- Portal link generation
- Notes

## Packages Configuration

- Create/edit packages
- Set tier order
- Configure price and currency
- Set max sponsors limit
- Enable/disable benefits
- Add custom benefits

## Public Sponsor Page

Displays confirmed sponsors grouped by package tier:

- Platinum (large logos, 2 per row)
- Gold (medium logos, 3 per row)
- Silver (smaller logos, 4 per row)
- Bronze (small logos, 5 per row)

Each logo links to sponsor website.

## Sponsor Portal

Self-service features:
- View package and benefits
- Update company profile
- Upload/change logo
- Update contact information

Access via token-based URL (no login required).

## Email Notifications

Available templates:
- Portal invitation
- Confirmation email
- Payment reminder

## Seed Data

Test sponsors included:
- TechCorp International (Platinum, confirmed)
- CloudScale Inc (Gold, confirmed)
- DataFlow Systems (Gold, confirmed unpaid)
- SecureNet Solutions (Silver, negotiating)
- AI Innovations Lab (Bronze, contacted)
- StartupXYZ (prospect)
