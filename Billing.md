# Billing Module

The billing module handles ticket sales, payment processing, order management, and check-in functionality for event editions.

## Overview

- **Ticket Types** — Configure tiers with pricing, quantities, and sales windows
- **Order Management** — Create, complete, cancel, refund orders
- **Payment Integration** — Stripe Checkout for paid tickets
- **Ticket Generation** — QR codes for digital tickets
- **Visual Ticket Customization** — Custom colors, logo, PDF export
- **Check-in System** — Validate and scan tickets at the event
- **Check-in Control Tower** — Real-time monitoring of field scanners
- **Mobile Scanner PWA** — Offline-capable scanning app
- **Email Notifications** — Order confirmations and refunds
- **Waitlist** — Queue for sold-out tickets

## Entities

### TicketType

Ticket tier configuration.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Ticket name (1-100 chars) |
| `description` | string | Ticket description (max 500 chars) |
| `price` | number | Amount in cents |
| `currency` | enum | EUR, USD, GBP |
| `quantity` | number | Total available |
| `quantitySold` | number | Already sold |
| `salesStartDate` | Date | Sales open |
| `salesEndDate` | Date | Sales close |
| `isActive` | boolean | Available for purchase |
| `order` | number | Display order |

### Order

Customer purchase.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `orderNumber` | string | Format: ORD-{timestamp}-{random} |
| `email` | string | Customer email |
| `firstName` | string | Customer first name |
| `lastName` | string | Customer last name |
| `status` | enum | pending, paid, cancelled, refunded |
| `totalAmount` | number | Amount in cents |
| `currency` | string | Currency code |
| `stripeSessionId` | string | Stripe Checkout session |
| `stripePaymentIntentId` | string | Stripe payment intent |
| `paidAt` | Date | Payment timestamp |
| `cancelledAt` | Date | Cancellation timestamp |

### Ticket

Individual ticket issued after payment.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `orderId` | FK | Parent order |
| `ticketTypeId` | FK | Ticket type |
| `editionId` | FK | Edition |
| `attendeeEmail` | string | Attendee email |
| `attendeeFirstName` | string | Attendee first name |
| `attendeeLastName` | string | Attendee last name |
| `ticketNumber` | string | Format: TKT-{timestamp}-{random} |
| `qrCode` | string | PNG data URL |
| `status` | enum | valid, used, cancelled |
| `checkedInAt` | Date | Check-in timestamp |
| `checkedInBy` | string | Staff user ID |

### Waitlist Entry

Queue for sold-out tickets.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Edition |
| `ticketTypeId` | FK | Ticket type |
| `email` | string | Contact email |
| `firstName` | string | First name |
| `lastName` | string | Last name |
| `status` | enum | waiting, notified, converted, expired |
| `position` | number | Queue position |
| `notifiedAt` | Date | Notification sent |
| `notificationExpiresAt` | Date | Expiration (default 48h) |
| `convertedOrderId` | FK | Resulting order |

## Order Status Flow

```
pending → paid → refunded
    ↓
cancelled
```

- `pending` → `paid` — Successful payment
- `pending` → `cancelled` — Cancellation or timeout
- `paid` → `refunded` — Refund processed

## Routes

### Public Routes

| Route | Description |
|-------|-------------|
| `/tickets/[editionSlug]` | Ticket selection |
| `/tickets/[editionSlug]/checkout` | Checkout form |
| `/tickets/[editionSlug]/confirmation` | Order confirmation |

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/billing/[editionSlug]` | Dashboard with stats and quick URLs |
| `/admin/billing/[editionSlug]/participants` | Order list |
| `/admin/billing/[editionSlug]/checkin` | Check-in Control Tower |
| `/admin/billing/[editionSlug]/checkin/stats` | Detailed check-in statistics |
| `/admin/billing/[editionSlug]/settings` | Ticket type management |

### Scanner PWA Routes

| Route | Description |
|-------|-------------|
| `/scan` | Edition selector |
| `/scan/[editionId]` | QR scanner interface |

### API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/billing/webhook` | POST | Stripe webhook handler |
| `/api/scan/tickets` | GET | Download tickets for offline cache |
| `/api/scan/tickets/updates` | GET | Get ticket status updates |
| `/api/scan/checkin` | POST | Check in a ticket |

## Billing Dashboard

The billing dashboard (`/admin/billing/[editionSlug]`) displays:

- Revenue and order statistics
- Ticket types with stock levels
- **Quick access URLs** with copy buttons:
  - Public tickets page: `/tickets/[slug]`
  - Scanner PWA: `/scan/[editionId]`

## Check-in Control Tower

The check-in page (`/admin/billing/[editionSlug]/checkin`) serves as a control center for event check-in operations.

### Left Column — Scanner Station

- Mode toggle: Manual entry or QR scanner
- Manual ticket number input
- QR code scanning with camera
- Success/error feedback

### Right Column — Live Dashboard

- **Global Stats**: Total checked in, active scanners count, progress percentage
- **Field Scanners**: List of staff members scanning tickets with:
  - Name
  - Number of scans
  - Last activity time
- **Recent Activity**: Live feed of the last 15 check-ins with:
  - Attendee name
  - Ticket number
  - Check-in time
  - Scanner name

### Features

- Auto-refresh every 10 seconds
- Manual refresh button
- Real-time monitoring of field staff activity

## Mobile Scanner PWA

A Progressive Web App for scanning tickets with offline support.

### Features

- **PWA installable** — Works on mobile devices as standalone app
- **QR scanning** — Uses html5-qrcode for automatic camera scanning
- **Offline mode** — Cache tickets locally for scanning without internet
- **Background sync** — Automatic bidirectional sync every 15 seconds:
  - Upload pending check-ins to server
  - Download ticket status updates from other scanners
- **Real-time stats** — Expected tickets, scanned count, errors
- **Visual feedback** — Green/red indicators for valid/invalid tickets

### Offline Flow

1. Staff downloads tickets for caching (requires online)
2. Scans tickets offline — stored in IndexedDB
3. Pending check-ins queued for sync
4. Background sync every 15 seconds (when online):
   - Uploads pending check-ins to server
   - Fetches ticket status updates from other scanners
   - Updates local cache to avoid duplicate check-ins

### Architecture

```
src/lib/features/billing/services/
├── ticket-cache-service.ts    # IndexedDB ticket cache
└── offline-sync-service.ts    # Sync queue management

src/routes/scan/
├── +layout.svelte             # PWA layout with online/offline status
├── +page.svelte               # Edition selector
└── [editionId]/+page.svelte   # Scanner interface

static/
├── manifest.json              # PWA manifest
└── sw.js                      # Service worker
```

## Stripe Integration

### Checkout Flow

1. User selects tickets
2. Submit checkout form
3. Create pending order
4. Create Stripe Checkout session
5. Redirect to Stripe
6. Payment completed
7. Webhook received
8. Complete order and generate tickets
9. Send confirmation email

### Webhook Events

- `checkout.session.completed` — Complete order
- `checkout.session.expired` — Cancel pending order

## Check-in Flow

```
Staff scans QR code / enters ticket number
→ Parse ticket number from QR JSON
→ Validate ticket exists and matches edition
→ Check status is 'valid'
→ Update status to 'used'
→ Record check-in time and staff
→ Display confirmation
```

## Visual Ticket Customization

Customize the appearance of digital tickets with colors, logo, and display options.

### Admin Route

| Route | Description |
|-------|-------------|
| `/admin/billing/[editionSlug]/design` | Ticket design customization |

### Customization Options

| Option | Description |
|--------|-------------|
| `primaryColor` | Main brand color (default: #3B82F6) |
| `backgroundColor` | Ticket background (default: #FFFFFF) |
| `textColor` | Text color (default: #1F2937) |
| `accentColor` | Accent/highlight color (default: #10B981) |
| `logoUrl` | Custom logo URL |
| `showVenue` | Toggle venue display |
| `showDate` | Toggle date display |
| `showQrCode` | Toggle QR code display |

### Features

- **Live Preview** — Real-time preview as you customize
- **Color Picker** — Visual color selection for all colors
- **Logo Upload** — Upload custom logo for tickets
- **PDF Export** — Download tickets as branded PDF

### API Endpoint

| Route | Method | Description |
|-------|--------|-------------|
| `/api/tickets/[ticketId]/pdf` | GET | Download ticket as PDF |

## Free Tickets

For free tickets (price = 0):

1. Create pending order
2. Immediately complete (no Stripe)
3. Generate tickets with QR codes
4. Send confirmation email

## PocketBase Collections

| Collection | Description |
|------------|-------------|
| `ticket_types` | Ticket tier configuration |
| `orders` | Customer orders |
| `order_items` | Line items per order |
| `billing_tickets` | Individual tickets with QR |
| `waitlist_entries` | Waitlist for sold-out tickets |
| `promo_codes` | Promotional discount codes |

## Environment Variables

```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

## Testing

### Unit Tests

- Domain entity validation (Zod schemas)
- Use case workflows
- Price calculations
- Status transitions

### E2E Tests

- Free ticket checkout flow
- Paid ticket checkout flow (mocked Stripe)
- Order management (cancel, refund)
- Check-in Control Tower functionality
- Scanner PWA functionality

```bash
pnpm test                                  # Unit tests
pnpm test:e2e tests/e2e/billing*.spec.ts   # Billing E2E tests
pnpm test:e2e tests/e2e/checkin.spec.ts    # Check-in Control Tower tests
pnpm test:e2e tests/e2e/scan.spec.ts       # Scanner PWA tests
```

## Related Pages

- [Architecture](Architecture)
- [Core](Core)
- [API Reference](API-Reference)
