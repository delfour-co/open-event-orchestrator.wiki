# API Reference

Open Event Orchestrator exposes a public REST API for integrations with external systems, websites, and mobile applications.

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

| Prefix | Environment | Description |
|--------|-------------|-------------|
| `oeo_live_` | Production | For production use |
| `oeo_test_` | Test | For development/testing |

### Permissions

API keys have granular permissions:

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

Returns API version and status.

**Response:**

```json
{
  "name": "Open Event Orchestrator API",
  "version": "1.0.0",
  "status": "ok"
}
```

---

### Organizations

#### List Organizations

```http
GET /api/v1/organizations
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number (default: 1) |
| `per_page` | number | Items per page (default: 20, max: 100) |

**Response:**

```json
{
  "data": [
    {
      "id": "abc123",
      "name": "Tech Community",
      "description": "A great tech community",
      "website": "https://example.com",
      "logoUrl": "https://...",
      "createdAt": "2024-01-01T00:00:00Z",
      "updatedAt": "2024-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "perPage": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

#### Get Organization

```http
GET /api/v1/organizations/:id
```

---

### Events

#### List Events

```http
GET /api/v1/events
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number |
| `per_page` | number | Items per page |
| `organization_id` | string | Filter by organization |

#### Get Event

```http
GET /api/v1/events/:id
```

---

### Editions

#### List Editions

```http
GET /api/v1/editions
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number |
| `per_page` | number | Items per page |
| `event_id` | string | Filter by event |
| `status` | string | Filter by status |

#### Get Edition

```http
GET /api/v1/editions/:id
```

**Response:**

```json
{
  "data": {
    "id": "def456",
    "name": "DevFest 2024",
    "slug": "devfest-2024",
    "year": 2024,
    "startDate": "2024-10-15",
    "endDate": "2024-10-16",
    "venue": "Convention Center",
    "city": "Paris",
    "country": "France",
    "status": "published"
  }
}
```

---

### Speakers

#### List Edition Speakers

```http
GET /api/v1/editions/:id/speakers
```

Returns speakers from accepted talks for the edition.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number |
| `per_page` | number | Items per page |

---

### Sessions

#### List Edition Sessions

```http
GET /api/v1/editions/:id/sessions
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number |
| `per_page` | number | Items per page |
| `type` | string | Filter by session type |
| `track_id` | string | Filter by track |

---

### Schedule

#### Get Edition Schedule

```http
GET /api/v1/editions/:id/schedule
```

Returns the complete schedule with rooms, tracks, and sessions.

**Response:**

```json
{
  "data": {
    "edition": { "id": "...", "name": "DevFest 2024" },
    "rooms": [
      { "id": "r1", "name": "Main Hall", "capacity": 500 }
    ],
    "tracks": [
      { "id": "t1", "name": "Web", "color": "#3b82f6" }
    ],
    "sessions": [
      {
        "id": "s1",
        "title": "Opening Keynote",
        "type": "keynote",
        "date": "2024-10-15",
        "startTime": "09:00",
        "endTime": "10:00",
        "room": { "id": "r1", "name": "Main Hall" },
        "track": { "id": "t1", "name": "Web", "color": "#3b82f6" },
        "speakers": [
          { "id": "sp1", "firstName": "Jane", "lastName": "Doe" }
        ]
      }
    ]
  }
}
```

---

### Ticket Types

#### List Edition Ticket Types

```http
GET /api/v1/editions/:id/ticket-types
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `active` | boolean | Filter active only (default: true) |

---

### Sponsors

#### List Edition Sponsors

```http
GET /api/v1/editions/:id/sponsors
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `confirmed` | boolean | Filter confirmed only (default: true) |

---

## Pagination

List endpoints support pagination:

```http
GET /api/v1/organizations?page=2&per_page=50
```

**Response includes:**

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

API requests are rate-limited per API key (default: 60 requests/minute).

**Response Headers:**

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 55
X-RateLimit-Reset: 1699999999
```

When rate limited, the API returns `429 Too Many Requests`.

---

## Errors

Errors follow a consistent format:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Edition not found"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `BAD_REQUEST` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Missing or invalid API key |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## Webhooks

Outgoing webhooks notify your systems of platform events.

### Configuration

Webhooks are configured in the admin panel at `/admin/api/webhooks`.

### Webhook Events

| Event | Description | Payload |
|-------|-------------|---------|
| `talk.submitted` | New CFP submission | Talk + Speaker |
| `talk.accepted` | Talk accepted | Talk |
| `talk.rejected` | Talk rejected | Talk |
| `order.created` | New order created | Order + Items |
| `order.completed` | Order completed | Order + Items + Tickets |
| `order.refunded` | Order refunded | Order |
| `ticket.checked_in` | Ticket checked in | Ticket + Attendee |
| `sponsor.confirmed` | Sponsor confirmed | EditionSponsor |

### Payload Signature

Webhooks are signed using HMAC-SHA256. Verify the signature:

```
X-OEO-Signature: sha256=abc123...
```

**Verification example (Node.js):**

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

## Documentation

- **Interactive docs:** `/api/docs` (Swagger UI)
- **OpenAPI spec:** `/api/v1/openapi.json`
- **Postman collection:** `/api/v1/postman.json`
