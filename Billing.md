# Billing Module

The billing module handles ticket sales, payment processing, order management, invoicing, and check-in functionality for event editions.

## Overview

- **Ticket Types** — Configure tiers with pricing, quantities, and sales windows
- **Order Management** — Create, complete, cancel, refund orders
- **Payment Providers** — Stripe, HelloAsso, or None (free tickets only)
- **Invoice Generation** — PDF invoices with French legal compliance
- **Ticket Generation** — QR codes for digital tickets
- **Visual Ticket Customization** — Custom colors, logo, PDF export
- **Check-in System** — Validate and scan tickets at the event
- **Check-in Control Tower** — Real-time monitoring of field scanners
- **Mobile Scanner PWA** — Offline-capable scanning app
- **Email Notifications** — Order confirmations, invoices, and refunds
- **Legal Documents** — Terms of Sale, Code of Conduct, Privacy Policy
- **Waitlist** — Queue for sold-out tickets

## Payment Provider Abstraction

The billing module uses a provider abstraction layer, allowing easy switching between payment providers per edition.

### Supported Providers

| Provider | Type | Configuration |
|----------|------|---------------|
| **Stripe** | Online payments | API keys in `.env` + Admin UI |
| **HelloAsso** | French associations | Admin UI only (OAuth2) |
| **None** | Free tickets only | No configuration needed |

### Provider Interface

All providers implement `PaymentProvider`:

```typescript
interface PaymentProvider {
  createCheckoutSession(params): Promise<CheckoutResult>
  handleWebhook(request): Promise<WebhookResult>
  createRefund(paymentId, amount?): Promise<RefundResult>
  getPaymentDetails(paymentId): Promise<PaymentDetails>
}
```

### Stripe Integration

1. Get test API keys from [Stripe Dashboard](https://dashboard.stripe.com/test/apikeys)
2. Add to `.env`:
   ```env
   STRIPE_SECRET_KEY=sk_test_...
   STRIPE_WEBHOOK_SECRET=whsec_...
   PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
   ```
3. Enable in Admin UI: Settings → Payment Provider → Stripe
4. Use Stripe CLI for local webhook forwarding:
   ```bash
   docker compose --profile stripe up
   ```
5. Test card: `4242 4242 4242 4242` (any future expiry, any CVC)

### HelloAsso Integration

1. Create app at [HelloAsso Partner Portal](https://admin.helloasso.com)
2. Configure in Admin UI: Settings → Payment Provider → HelloAsso
   - Client ID and Client Secret
   - Organization Slug
   - API Base URL (`https://api.helloasso-sandbox.com` for testing)
3. OAuth2 tokens are managed automatically with refresh

### Webhook Handling

- All webhooks route to `/api/billing/webhook`
- Idempotence via `processed_payment_events` collection
- Sponsor webhooks identified by `metadata.type === 'sponsor_package'`

## Invoice Generation

### PDF Invoices

French-compliant PDF invoices generated with `pdf-lib`:

- Sequential numbering: `F-YYYY-NNNNNN` (tickets), `SPO-YYYYMMDD-XXXXXX` (sponsors)
- Mandatory mentions: SIRET, TVA intracommunautaire, RCS
- Billing address and PO number support
- VAT reverse charge for intracommunity sponsors
- Invoice PDF archival in PocketBase

### Credit Notes

- Generated on refund with reference to original invoice
- Sequential numbering: `AV-YYYY-NNNNNN`
- Same legal compliance as invoices

## Legal Documents

### Editor

Dedicated page at `/admin/editions/[editionSlug]/settings/legal-documents`:

- Drive-style card view showing document status
- Split Markdown editor with live preview
- Template generation pre-filled with organization data
- Three document types:
  - **Terms of Sale** — Required for paid tickets
  - **Code of Conduct** — Event rules and behavior policy
  - **Privacy Policy** — GDPR-compliant data handling

### Consent

- Legal consent checkboxes on ticket checkout pages
- Legal consent checkboxes on sponsor checkout pages
- Links to full document text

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
| `paymentProvider` | string | stripe, helloasso, none |
| `paymentSessionId` | string | Provider checkout session ID |
| `paymentIntentId` | string | Provider payment reference |
| `billingAddress` | json | Billing address fields |
| `purchaseOrderNumber` | string | Customer PO number |
| `invoiceNumber` | string | Sequential invoice number |
| `invoicePdfUrl` | string | Archived invoice PDF URL |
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

## Order Status Flow

```
pending → paid → refunded
    ↓
cancelled
```

- `pending` → `paid` — Successful payment (or immediate for free tickets)
- `pending` → `cancelled` — Cancellation or timeout
- `paid` → `refunded` — Refund processed via provider

## Routes

### Public Routes

| Route | Description |
|-------|-------------|
| `/tickets/[editionSlug]` | Ticket selection |
| `/tickets/[editionSlug]/checkout` | Checkout form with billing address |
| `/tickets/[editionSlug]/confirmation` | Order confirmation |

### Admin Routes

| Route | Description |
|-------|-------------|
| `/admin/billing/[editionSlug]` | Dashboard with stats and quick URLs |
| `/admin/billing/[editionSlug]/participants` | Order list |
| `/admin/billing/[editionSlug]/checkin` | Check-in Control Tower |
| `/admin/billing/[editionSlug]/checkin/stats` | Detailed check-in statistics |
| `/admin/billing/[editionSlug]/settings` | Ticket type management |
| `/admin/billing/[editionSlug]/design` | Ticket design customization |
| `/admin/editions/[editionSlug]/settings/legal-documents` | Legal documents editor |

### Scanner PWA Routes

| Route | Description |
|-------|-------------|
| `/scan` | Edition selector |
| `/scan/[editionId]` | QR scanner interface |

### API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/billing/webhook` | POST | Payment webhook handler (Stripe + HelloAsso) |
| `/api/scan/tickets` | GET | Download tickets for offline cache |
| `/api/scan/tickets/updates` | GET | Get ticket status updates |
| `/api/scan/checkin` | POST | Check in a ticket |
| `/api/tickets/[ticketId]/pdf` | GET | Download ticket as PDF |

## PocketBase Collections

| Collection | Description |
|------------|-------------|
| `ticket_types` | Ticket tier configuration |
| `orders` | Customer orders |
| `order_items` | Line items per order |
| `billing_tickets` | Individual tickets with QR |
| `waitlist_entries` | Waitlist for sold-out tickets |
| `promo_codes` | Promotional discount codes |
| `processed_payment_events` | Webhook idempotence tracking |

## Testing

### Unit Tests

- Domain entity validation (Zod schemas)
- Use case workflows
- Price calculations and invoice numbering
- PDF generation (invoices, credit notes)
- Payment provider abstraction
- Webhook idempotence

### E2E Tests

- Free ticket checkout flow
- Paid ticket checkout UI
- Sponsor checkout UI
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
- [Sponsoring](Sponsoring)
