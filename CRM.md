# CRM Module

The CRM module manages contacts, segments, email campaigns, and GDPR compliance.

## Overview

- **Contacts** — Unified contact database per event
- **Sources** — Auto-sync from CFP and Billing
- **Segments** — Dynamic filtering with rules
- **Campaigns** — Email campaigns with scheduling
- **Templates** — Reusable email templates
- **Consent** — GDPR compliance management

## Entities

### Contact

Unified contact record.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `eventId` | FK | Parent event |
| `email` | string | Email address |
| `firstName` | string | First name |
| `lastName` | string | Last name |
| `company` | string | Company name |
| `jobTitle` | string | Job title |
| `phone` | string | Phone number |
| `bio` | string | Biography |
| `twitter` | string | Twitter handle |
| `linkedin` | string | LinkedIn URL |
| `github` | string | GitHub username |
| `city` | string | City |
| `country` | string | Country |
| `source` | enum | speaker, attendee, sponsor, manual, import |
| `tags` | array | Custom tags |
| `notes` | string | Internal notes |
| `unsubscribeToken` | string | One-click unsubscribe |

### ContactEditionLink

Links contact to edition with roles.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `contactId` | FK | Contact |
| `editionId` | FK | Edition |
| `roles` | array | speaker, attendee, sponsor |
| `speakerId` | FK | Optional speaker reference |

### Consent

GDPR consent record.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `contactId` | FK | Contact |
| `type` | enum | marketing_email, data_sharing, analytics |
| `status` | enum | granted, denied, withdrawn |
| `grantedAt` | Date | Consent timestamp |
| `withdrawnAt` | Date | Withdrawal timestamp |
| `source` | enum | form, import, api, manual |

### Segment

Dynamic contact filter.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `eventId` | FK | Parent event |
| `editionId` | FK | Optional edition scope |
| `name` | string | Segment name |
| `description` | string | Segment description |
| `criteria` | JSON | Filter rules |
| `isStatic` | boolean | Static vs dynamic |
| `contactCount` | number | Cached count |

**Criteria Example:**
```json
{
  "match": "all",
  "rules": [
    { "field": "source", "operator": "equals", "value": "speaker" },
    { "field": "city", "operator": "equals", "value": "Paris" }
  ]
}
```

### EmailTemplate

Reusable email template.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `eventId` | FK | Parent event |
| `name` | string | Template name |
| `subject` | string | Email subject |
| `bodyHtml` | string | HTML body |
| `bodyText` | string | Text body |
| `variables` | array | Available variables |

**Variables:**
- `{{firstName}}`, `{{lastName}}`
- `{{email}}`, `{{company}}`
- `{{eventName}}`, `{{editionName}}`

### EmailCampaign

Email campaign.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `eventId` | FK | Parent event |
| `editionId` | FK | Optional edition |
| `name` | string | Campaign name |
| `templateId` | FK | Base template |
| `segmentId` | FK | Target segment |
| `subject` | string | Email subject |
| `bodyHtml` | string | HTML body |
| `bodyText` | string | Text body |
| `status` | enum | draft, scheduled, sending, sent, cancelled |
| `scheduledAt` | Date | Scheduled send time |
| `sentAt` | Date | Actual send time |
| `totalRecipients` | number | Total recipients |
| `totalSent` | number | Successfully sent |
| `totalFailed` | number | Failed sends |

## Routes

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/crm/[editionSlug]` | Contact list |
| `/admin/crm/[editionSlug]/contacts/[id]` | Contact detail |
| `/admin/crm/[editionSlug]/segments` | Segment management |
| `/admin/crm/[editionSlug]/campaigns` | Campaign list |
| `/admin/crm/[editionSlug]/templates` | Template management |

### Public Routes

| Route | Description |
|-------|-------------|
| `/unsubscribe/[token]` | One-click unsubscribe |

## Contact Sources

| Source | Description |
|--------|-------------|
| `speaker` | Auto-synced from CFP speakers |
| `attendee` | Auto-synced from ticket purchases |
| `sponsor` | Sponsor contacts |
| `manual` | Manually created |
| `import` | CSV import |

## CSV Import

Import options:
- **Merge** — Update existing, create new
- **Skip** — Only create new contacts
- **Overwrite** — Replace all fields

Required fields: `email`, `firstName`, `lastName`

## CSV Export

Select fields to export:
- Basic info (name, email, company)
- Social profiles
- Tags and notes
- Consent status

## Campaign Workflow

```
draft → scheduled → sending → sent
    ↓
cancelled
```

1. Create campaign (from template or blank)
2. Select target segment
3. Preview and test send
4. Schedule or send immediately
5. Track delivery stats

## GDPR Compliance

### Consent Types

| Type | Description |
|------|-------------|
| `marketing_email` | Email marketing opt-in |
| `data_sharing` | Share with sponsors |
| `analytics` | Usage tracking |

### One-Click Unsubscribe

All marketing emails include unsubscribe link:
- `/unsubscribe/{token}`
- Immediately withdraws marketing consent
- No login required
