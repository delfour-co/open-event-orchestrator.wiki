# API Reference

Open Event Orchestrator exposes a public REST API for integrations with external systems, websites, and mobile applications. It also includes an internal event bus and Slack notifications.

## Quick Start

```bash
# Get API information
curl https://your-instance.com/api/v1

# List organizations (with authentication)
curl -H "Authorization: Bearer oeo_live_xxxxx" \
  https://your-instance.com/api/v1/organizations
```

## Authentication

### API Keys

All API requests require an API key in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

API keys are created in the admin dashboard at `/admin/api/keys`.

### Key Types

| Prefix | Environment |
|--------|-------------|
| `oeo_live_` | Production |
| `oeo_test_` | Test/Development |

### Permissions

| Permission | Description |
|------------|-------------|
| `read:organizations` | List and view organizations |
| `read:events` | List and view events |
| `read:editions` | List and view editions |
| `read:speakers` | List and view speakers |
| `read:talks` | List and view talks |
| `read:sessions` | List and view sessions |
| `read:schedule` | Get full schedule |
| `read:ticket-types` | List ticket types |
| `read:sponsors` | List sponsors |
| `write:orders` | Create orders |

### Scoping

API keys can be scoped to limit access:
- **Organization scope** — Access only that organization's data
- **Event scope** — Access only that event's data
- **Edition scope** — Access only that edition's data

---

## Endpoints

### API Info

```http
GET /api/v1
```

### Organizations

```http
GET /api/v1/organizations
GET /api/v1/organizations/:id
```

### Events

```http
GET /api/v1/events
GET /api/v1/events/:id
```

### Editions

```http
GET /api/v1/editions
GET /api/v1/editions/:id
GET /api/v1/editions/:id/schedule
GET /api/v1/editions/:id/speakers
GET /api/v1/editions/:id/sessions
GET /api/v1/editions/:id/ticket-types
GET /api/v1/editions/:id/sponsors
```

---

## Pagination

```http
GET /api/v1/organizations?page=2&per_page=50
```

**Response:**

```json
{
  "data": [...],
  "meta": {
    "page": 2,
    "perPage": 50,
    "total": 150,
    "totalPages": 3
  }
}
```

---

## Rate Limiting

Default: 60 requests/minute per API key.

**Headers:**

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 55
X-RateLimit-Reset: 1699999999
```

---

## Errors

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Edition not found"
  }
}
```

| Code | HTTP Status |
|------|-------------|
| `BAD_REQUEST` | 400 |
| `UNAUTHORIZED` | 401 |
| `FORBIDDEN` | 403 |
| `NOT_FOUND` | 404 |
| `RATE_LIMITED` | 429 |
| `INTERNAL_ERROR` | 500 |

---

## Webhooks

Outgoing webhooks notify your systems of platform events.

### Webhook Events

| Event | Description |
|-------|-------------|
| `talk.submitted` | New CFP submission |
| `talk.accepted` | Talk accepted |
| `talk.rejected` | Talk rejected |
| `order.created` | New order created |
| `order.completed` | Order completed |
| `order.refunded` | Order refunded |
| `ticket.checked_in` | Ticket checked in |
| `sponsor.confirmed` | Sponsor confirmed |

### Payload Signature

Webhooks are signed using HMAC-SHA256:

```
X-OEO-Signature: sha256=abc123...
```

**Verification (Node.js):**

```javascript
const crypto = require('crypto');

function verifySignature(payload, signature, secret) {
  const expected = 'sha256=' + crypto
    .createHmac('sha256', secret)
    .update(JSON.stringify(payload))
    .digest('hex');
  return signature === expected;
}
```

### Retry Policy

Failed deliveries are retried up to 3 times with exponential backoff.

---

## Internal Event Bus

The event bus provides decoupled pub/sub for internal integrations.

### Supported Events

| Category | Events |
|----------|--------|
| **CFP** | `talk.submitted`, `talk.accepted`, `talk.rejected`, `talk.withdrawn`, `talk.confirmed`, `talk.declined`, `review.created`, `review.updated` |
| **Billing** | `order.created`, `order.completed`, `order.cancelled`, `order.refunded`, `ticket.generated`, `ticket.checked_in` |
| **CRM** | `contact.created`, `contact.updated`, `contact.deleted`, `segment.updated`, `campaign.sent` |
| **Planning** | `session.created`, `session.updated`, `session.deleted`, `schedule.published` |
| **Sponsoring** | `sponsor.created`, `sponsor.confirmed`, `sponsor.payment_received` |

### Usage

```typescript
import { eventBus } from '$lib/server/event-bus'

// Subscribe to events
eventBus.subscribe('order.completed', async (event) => {
  console.log('Order completed:', event.payload.orderId)
})

// Subscribe to all events in a category
eventBus.subscribe('order.*', allOrdersHandler)

// Emit events (fire-and-forget)
eventBus.emit('order.completed', {
  orderId: 'order-123',
  editionId: 'edition-456',
  timestamp: new Date()
})

// Emit and wait for all handlers
await eventBus.emitAndWait('order.completed', payload)
```

### Features

- **Fire-and-forget** — `emit()` returns immediately
- **Handler isolation** — One failure doesn't affect others
- **Priority ordering** — Higher priority handlers execute first
- **Wildcard subscriptions** — Subscribe to `category.*` patterns

---

## Slack Integration

Send notifications to Slack channels for important events.

### Notification Types

| Type | Description |
|------|-------------|
| `new_talk_submitted` | New CFP submission received |
| `talk_accepted` | Talk accepted by reviewers |
| `new_order` | New ticket order created |
| `order_completed` | Payment received |
| `order_refunded` | Order refunded |
| `ticket_checked_in` | Attendee checked in |
| `sponsor_confirmed` | New sponsor confirmed |
| `daily_summary` | Daily stats summary |

### Configuration

```typescript
import { createSlackService } from '$lib/server/slack-service'

const slack = createSlackService({
  webhookUrl: 'https://hooks.slack.com/services/...',
  defaultChannel: '#events',
  enabled: true
})

await slack.notify('new_order', {
  orderNumber: 'ORD-123',
  customerName: 'John Doe',
  amount: 150,
  currency: 'EUR'
})
```

---

## Embeddable Widgets

Web components for embedding on external websites.

### Schedule Widget

```html
<script src="https://your-instance.com/widgets/oeo-schedule.js"></script>
<oeo-schedule
  api-url="https://your-instance.com/api/v1"
  api-key="oeo_live_xxxxx"
  edition-id="abc123">
</oeo-schedule>
```

### Speakers Widget

```html
<script src="https://your-instance.com/widgets/oeo-speakers.js"></script>
<oeo-speakers
  api-url="https://your-instance.com/api/v1"
  api-key="oeo_live_xxxxx"
  edition-id="abc123">
</oeo-speakers>
```

### Ticket Button Widget

```html
<script src="https://your-instance.com/widgets/oeo-tickets.js"></script>
<oeo-tickets
  api-url="https://your-instance.com/api/v1"
  api-key="oeo_live_xxxxx"
  edition-id="abc123">
</oeo-tickets>
```

---

## Admin UI

| Route | Description |
|-------|-------------|
| `/admin/api` | API dashboard |
| `/admin/api/keys` | API key management |
| `/admin/api/webhooks` | Webhook configuration |

---

## Documentation

- **Interactive docs:** `/api/docs` (Swagger UI)
- **OpenAPI spec:** `/api/v1/openapi.json`
- **Postman collection:** `/api/v1/postman.json`
