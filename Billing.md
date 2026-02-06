# Billing Module

The billing module handles ticket sales, payment processing, order management, and check-in.

## Overview

- **Ticket Types** — Configure tiers with pricing and quantities
- **Order Management** — Create, complete, cancel, refund
- **Payment Integration** — Stripe Checkout
- **Ticket Generation** — QR codes for digital tickets
- **Check-in System** — Validate tickets at the event
- **Email Notifications** — Confirmations and refunds

## Entities

### TicketType

Ticket tier configuration.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `editionId` | FK | Parent edition |
| `name` | string | Ticket name |
| `description` | string | Ticket description |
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
| `orderNumber` | string | ORD-{timestamp}-{random} |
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
| `ticketNumber` | string | TKT-{timestamp}-{random} |
| `qrCode` | string | PNG data URL |
| `status` | enum | valid, used, cancelled |
| `checkedInAt` | Date | Check-in timestamp |
| `checkedInBy` | string | Staff user ID |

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
| `/admin/billing/[editionSlug]` | Dashboard with stats |
| `/admin/billing/[editionSlug]/participants` | Order list |
| `/admin/billing/[editionSlug]/checkin` | Check-in interface |
| `/admin/billing/[editionSlug]/settings` | Ticket type management |

### API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/billing/webhook` | POST | Stripe webhook handler |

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

1. Staff scans QR code or enters ticket number
2. Validate ticket exists and matches edition
3. Check status is `valid`
4. Update status to `used`
5. Record timestamp and staff member
6. Display confirmation

## Environment Variables

```env
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

## Free Tickets

For free tickets (price = 0):
1. Create pending order
2. Immediately complete (no Stripe)
3. Generate tickets with QR codes
4. Send confirmation email
