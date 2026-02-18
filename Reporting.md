# Reporting Module

The Reporting module provides comprehensive dashboards, analytics, alerts, and automated reports for event editions.

## Overview

The Reporting module enables:

- **Dashboards** with real-time KPIs across all domains (Ticketing, CFP, Planning, Sponsoring, Budget)
- **Distribution Charts** visualizing data breakdowns (tickets by type, talks by category, etc.)
- **Alert System** with configurable thresholds and notifications
- **Automated Reports** scheduled email reports with preset templates
- **Metrics Aggregation** centralized stats collection from all modules

## Routes

| Route | Description |
|-------|-------------|
| `/admin/reporting` | Edition selector — choose which edition to view |
| `/admin/reporting/[editionSlug]` | Main dashboard with KPIs and charts |
| `/admin/reporting/[editionSlug]/alerts` | Alert management and threshold configuration |
| `/admin/reporting/[editionSlug]/reports` | Automated report configuration |

## Data Model

### AlertThreshold

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | string | Relation to editions collection |
| `name` | string | Threshold name (1-200 chars) |
| `description` | string | Optional description |
| `metricSource` | enum | Metric to monitor (see Metric Sources) |
| `operator` | enum | `lt`, `lte`, `eq`, `gte`, `gt`, `ne` |
| `thresholdValue` | number | Value to compare against |
| `level` | enum | `info`, `warning`, `critical` |
| `enabled` | boolean | Whether threshold is active |
| `notifyByEmail` | boolean | Send email notifications |
| `notifyInApp` | boolean | Show in-app notifications |
| `emailRecipients` | json | Array of email addresses |
| `lastTriggeredAt` | date | Last time alert was triggered |

**Metric Sources:**
- `billing_sales` — Total tickets sold
- `billing_revenue` — Total revenue
- `billing_capacity` — Capacity utilization %
- `cfp_submissions` — Total submissions
- `cfp_pending_reviews` — Talks awaiting review
- `cfp_acceptance_rate` — Acceptance rate %
- `planning_scheduled` — Scheduled sessions count
- `budget_utilization` — Budget utilization %

**Comparison Operators:**
| Operator | Label | Description |
|----------|-------|-------------|
| `lt` | Less than | Value < threshold |
| `lte` | Less than or equal | Value <= threshold |
| `eq` | Equal to | Value == threshold |
| `gte` | Greater than or equal | Value >= threshold |
| `gt` | Greater than | Value > threshold |
| `ne` | Not equal to | Value != threshold |

### Alert

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `thresholdId` | string | Relation to alert_thresholds |
| `editionId` | string | Relation to editions collection |
| `level` | enum | `info`, `warning`, `critical` |
| `status` | enum | `active`, `acknowledged`, `resolved`, `dismissed` |
| `message` | string | Alert message |
| `metricValue` | number | Current metric value when triggered |
| `thresholdValue` | number | Threshold value that was crossed |
| `acknowledgedBy` | string | User who acknowledged |
| `acknowledgedAt` | date | Acknowledgement timestamp |
| `resolvedAt` | date | Resolution timestamp |

**Alert Status Flow:**
```
active → acknowledged → resolved
       → dismissed
```

### ReportConfig

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | string | Relation to editions collection |
| `name` | string | Report name (1-200 chars) |
| `enabled` | boolean | Whether report is active |
| `frequency` | enum | `daily`, `weekly`, `monthly` |
| `dayOfWeek` | enum | Monday-Sunday (for weekly) |
| `dayOfMonth` | number | 1-31 (for monthly) |
| `timeOfDay` | string | HH:MM format |
| `timezone` | string | IANA timezone (e.g., Europe/Paris) |
| `recipientRoles` | json | Array of roles: `owner`, `admin`, `organizer` |
| `recipients` | json | Array of `{email, name}` objects |
| `sections` | json | Array of sections to include |
| `lastSentAt` | date | Last send timestamp |
| `nextScheduledAt` | date | Next scheduled send |

**Report Sections:**
- `cfp` — Call for Papers stats
- `billing` — Ticketing and revenue stats
- `planning` — Schedule and sessions stats
- `crm` — Contact and attendee stats
- `budget` — Budget utilization stats
- `sponsoring` — Sponsor stats

## Features

### 1. Dashboard

The main dashboard displays real-time KPIs organized by domain:

**Ticketing Section:**
- Revenue (formatted with currency)
- Tickets Sold (with capacity progress)
- Check-in Rate (percentage)
- Orders count

**Call for Papers Section:**
- Submissions count
- Pending Reviews (with status indicator)
- Accepted talks count
- Speakers count

**Planning Section:**
- Total Sessions
- Tracks count
- Rooms count
- Unscheduled sessions (warning if > 0)

**Sponsoring Section:**
- Sponsorship Value (total)
- Confirmed sponsors count
- Total sponsors count

**Budget Section:**
- Total Budget
- Spent amount
- Remaining amount (color-coded)

**Distribution Charts:**
- Tickets by Type (donut chart)
- Submission Status (donut chart)
- Talks by Category (horizontal bar)
- Talks by Format (horizontal bar)
- Sessions by Track (horizontal bar)
- Sponsor Status (donut chart)

### 2. Alert System

Configure thresholds to receive notifications when metrics cross defined values.

**Alert Presets:**

| Preset | Metric | Condition | Level |
|--------|--------|-----------|-------|
| Low Ticket Sales | billing_sales | < 50 | warning |
| Low Revenue | billing_revenue | < 10000 | critical |
| Pending Reviews Backlog | cfp_pending_reviews | > 20 | info |
| Low Acceptance Rate | cfp_acceptance_rate | < 25% | warning |
| Budget Overrun | budget_utilization | > 90% | critical |

**Alert Management:**
- View active alerts with level indicators
- Acknowledge alerts (marks as seen)
- Resolve alerts (marks as fixed)
- Dismiss alerts (ignores)
- View alert history

### 3. Automated Reports

Schedule recurring email reports with customizable content.

**Report Presets:**

| Preset | Frequency | Day/Time | Recipients | Sections |
|--------|-----------|----------|------------|----------|
| Weekly Summary | Weekly | Monday 09:00 | Admin, Organizer | CFP, Billing, Planning |
| Daily Sales | Daily | 08:00 | Admin | Billing |
| Monthly Overview | Monthly | 1st 10:00 | Owner, Admin | All sections |
| CFP Weekly | Weekly | Friday 17:00 | Admin, Organizer | CFP |

**Report Actions:**
- Create/edit/delete report configurations
- Enable/disable reports
- Send test report to specific email
- View last sent and next scheduled dates

## UI Components

### MetricCard

Displays a single metric value with optional trend indicator.

```svelte
<MetricCard
  title="Revenue"
  value={12500}
  format="currency"
  trend={{ direction: 'up', value: 15 }}
/>
```

### ProgressCard

Displays a metric with progress bar showing completion.

```svelte
<ProgressCard
  title="Tickets Sold"
  current={450}
  total={500}
  format="number"
/>
```

### DonutChart

Displays distribution data as a pie/donut chart.

```svelte
<DonutChart
  title="Tickets by Type"
  data={[
    { label: 'Standard', value: 300, color: '#3b82f6' },
    { label: 'VIP', value: 50, color: '#eab308' }
  ]}
/>
```

### HorizontalBarChart

Displays distribution data as horizontal bars.

```svelte
<HorizontalBarChart
  title="Talks by Category"
  data={[
    { label: 'Web', value: 25 },
    { label: 'Mobile', value: 18 },
    { label: 'DevOps', value: 12 }
  ]}
/>
```

## Database Collections

| Collection | Description |
|------------|-------------|
| `alert_thresholds` | Threshold configurations |
| `alerts` | Triggered alert instances |
| `report_configs` | Automated report configurations |

## Testing

### Unit Tests

Tests located in `src/lib/features/reporting/**/*.test.ts`:

- Domain tests for metrics, dashboard, widget, alert-threshold, alert, report-config
- Service tests for dashboard-metrics, threshold-evaluation, alert-notification, report-generator, report-scheduler
- UI tests for dashboard-helpers, presets

### E2E Tests

Tests located in `tests/e2e/reporting.spec.ts`:

- Edition selector
- Dashboard KPIs and charts
- Alert management
- Threshold presets
- Report configuration
- Access control

## Related Documentation

- [Budget](Budget)
- [Billing](Billing)
- [CFP](CFP)
- [Planning](Planning)
- [Sponsoring](Sponsoring)
