# Database Seeding

This guide explains how to set up and seed the database with test data for local development.

## Quick Start

```bash
# Start PocketBase and initialize with test data
docker compose up -d
pnpm db:init
```

Or reset everything from scratch:

```bash
pnpm db:reset
```

## Available Scripts

| Script | Description |
|--------|-------------|
| `pnpm db:init` | Initialize PocketBase with superuser and seed data |
| `pnpm db:reset` | Reset database completely and re-seed |
| `pnpm seed` | Run seed script only (requires PocketBase running) |

## Test Accounts

After seeding, the following test accounts are available:

| Email | Password | Role |
|-------|----------|------|
| `admin@example.com` | `admin123` | Organizer (Owner) |
| `speaker@example.com` | `speaker123` | Speaker |
| `speaker2@example.com` | `speaker123` | Speaker |
| `reviewer@example.com` | `reviewer123` | Reviewer |
| `marie@example.com` | `volunteer123` | Organizer (Staff) |
| `pierre@example.com` | `volunteer123` | Organizer (Staff) |
| `sophie@example.com` | `volunteer123` | Organizer (Staff) |

## PocketBase Admin

- **URL**: http://localhost:8090/_/
- **Email**: `admin@pocketbase.local`
- **Password**: `adminpassword123`

## Seed Data Overview

The seed script creates a complete demo environment:

### Organization & Event Structure

```
Demo Conference Org (organization)
└── DevFest (event)
    └── DevFest Paris 2025 (edition)
        ├── Categories (5)
        ├── Formats (4)
        ├── Speakers (2)
        ├── Talks (13)
        ├── Reviews (7)
        ├── Rooms (3)
        ├── Tracks (3)
        ├── Slots (33)
        ├── Sessions (13)
        ├── Room Assignments (4)
        ├── Ticket Types (4)
        ├── Orders (10)
        ├── Tickets (17)
        ├── CRM Contacts (10)
        ├── Segments (4)
        ├── Email Templates (3)
        ├── Email Campaigns (2)
        ├── Budget (50,000 EUR, approved)
        ├── Budget Categories (7)
        ├── Budget Transactions (10)
        ├── Budget Quotes (3)
        ├── Budget Invoices (2)
        ├── Reimbursement Requests (2)
        ├── Sponsors (6)
        ├── Sponsor Packages (4)
        └── Edition Sponsors (6)
```

### Categories

| Name | Color |
|------|-------|
| Web Development | blue |
| Mobile | green |
| Cloud & DevOps | purple |
| AI & Machine Learning | orange |
| Security | red |

### Formats

| Name | Duration |
|------|----------|
| Lightning Talk | 15 min |
| Conference Talk | 45 min |
| Deep Dive | 60 min |
| Workshop | 120 min |

### Rooms

| Name | Capacity | Equipment |
|------|----------|-----------|
| Grand Amphithéâtre | 500 | Projector, screen, mic, video, streaming, wifi, wheelchair |
| Salle Turing | 150 | Projector, screen, mic, wifi, power outlets |
| Salle Lovelace | 80 | Projector, whiteboard, wifi, power, A/C |

### Tracks

| Name | Color |
|------|-------|
| Web & Frontend | #3B82F6 |
| Cloud & Backend | #8B5CF6 |
| AI & Data | #F59E0B |

### Ticket Types

| Name | Price | Quantity |
|------|-------|----------|
| Early Bird | 49 EUR | 50 |
| Standard | 99 EUR | 200 |
| VIP | 199 EUR | 30 |
| Student | Free | 100 |

### Sponsors

| Sponsor | Package | Status |
|---------|---------|--------|
| TechCorp International | Platinum | confirmed (paid) |
| CloudScale Inc | Gold | confirmed (paid) |
| DataFlow Systems | Gold | confirmed (unpaid) |
| SecureNet Solutions | Silver | negotiating |
| AI Innovations Lab | Bronze | contacted |
| StartupXYZ | - | prospect |

### Budget Categories

| Category | Planned Amount |
|----------|----------------|
| Venue | 15,000 EUR |
| Catering | 8,000 EUR |
| Speakers | 5,000 EUR |
| Marketing | 3,000 EUR |
| Equipment | 4,000 EUR |
| Staff | 2,000 EUR |
| Other | 3,000 EUR |

## Test URLs

After seeding, you can access:

- **Public CFP**: http://localhost:5173/cfp/devfest-paris-2025
- **Admin Dashboard**: http://localhost:5173/admin/cfp/devfest-paris-2025/submissions
- **Public Schedule**: http://localhost:5173/schedule/devfest-paris-2025
- **Ticket Purchase**: http://localhost:5173/tickets/devfest-paris-2025
- **Sponsor Page**: http://localhost:5173/sponsors/devfest-paris-2025

## Speaker Tokens

For E2E testing, fixed tokens are generated for speaker portal access:

| Speaker | Token |
|---------|-------|
| Jane Speaker | `aaaa...` (64 chars of 'a') |
| John Talker | `bbbb...` (64 chars of 'b') |

Access speaker submissions at:
- `/cfp/devfest-paris-2025/submissions?token=aaaa...`
- `/cfp/devfest-paris-2025/submissions?token=bbbb...`

## Environment Variables

You can customize the seed behavior with environment variables:

```bash
# PocketBase connection
PUBLIC_POCKETBASE_URL=http://localhost:8090

# Superuser credentials
PB_ADMIN_EMAIL=admin@pocketbase.local
PB_ADMIN_PASSWORD=adminpassword123

# Docker container name
POCKETBASE_CONTAINER=oeo-pocketbase
```

## Troubleshooting

### PocketBase not ready

If you see "Timeout waiting for PocketBase", make sure the container is running:

```bash
docker compose up -d
docker ps
```

### Permission errors on reset

If `db:reset` fails with permission errors, the script uses Docker to clean the data directory. Make sure Docker is running and you have access to run containers.

### Authentication fails

If the seed script can't authenticate:

1. Check PocketBase is running: `curl http://localhost:8090/api/health`
2. Verify superuser exists: Access http://localhost:8090/_/
3. Check credentials match environment variables

### Collections already exist

The seed script is idempotent - it checks for existing data before creating. If you want a completely fresh database, use `pnpm db:reset`.

## Related Documentation

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development Guide](Development-Guide)
