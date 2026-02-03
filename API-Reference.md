# API Reference

Open Event Orchestrator exposes a REST API for integrations.

> **Note:** The public API (Phase 5) is not yet implemented. This page documents the planned API structure.

## Authentication

### API Keys

API requests require an API key in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

API keys are scoped to an organization and can be managed in the admin dashboard.

## Endpoints

### Organizations

#### Get Organization

```http
GET /api/v1/organizations/:slug
```

**Response:**

```json
{
  "id": "abc123",
  "name": "Tech Community",
  "slug": "tech-community",
  "description": "A great tech community",
  "logo": "https://example.com/logo.png",
  "website": "https://example.com"
}
```

### Events

#### List Events

```http
GET /api/v1/organizations/:slug/events
```

#### Get Event

```http
GET /api/v1/events/:slug
```

### Editions

#### List Editions

```http
GET /api/v1/events/:slug/editions
```

#### Get Edition

```http
GET /api/v1/editions/:slug
```

**Response:**

```json
{
  "id": "def456",
  "name": "DevFest 2024",
  "slug": "devfest-2024",
  "year": 2024,
  "startDate": "2024-10-15T09:00:00Z",
  "endDate": "2024-10-16T18:00:00Z",
  "venue": "Convention Center",
  "city": "Paris",
  "country": "France",
  "status": "published"
}
```

### Speakers

#### List Speakers

```http
GET /api/v1/editions/:slug/speakers
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | number | Page number (default: 1) |
| `limit` | number | Items per page (default: 20, max: 100) |

### Talks

#### List Talks

```http
GET /api/v1/editions/:slug/talks
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status (accepted, etc.) |
| `category` | string | Filter by category ID |
| `format` | string | Filter by format ID |

### Schedule

#### Get Schedule

```http
GET /api/v1/editions/:slug/schedule
```

**Response:**

```json
{
  "days": [
    {
      "date": "2024-10-15",
      "sessions": [
        {
          "id": "sess1",
          "title": "Opening Keynote",
          "startTime": "09:00",
          "endTime": "10:00",
          "room": "Main Hall",
          "track": "General",
          "speakers": [
            { "name": "Jane Doe", "photo": "..." }
          ]
        }
      ]
    }
  ]
}
```

### Export Formats

#### iCal Export

```http
GET /api/v1/editions/:slug/schedule.ics
```

#### JSON Export

```http
GET /api/v1/editions/:slug/schedule.json
```

## Pagination

List endpoints support pagination:

```http
GET /api/v1/editions/:slug/speakers?page=2&limit=20
```

**Response Headers:**

```
X-Total-Count: 150
X-Page: 2
X-Limit: 20
X-Total-Pages: 8
```

## Rate Limiting

API requests are rate limited:

- **100 requests per minute** per API key
- Rate limit headers are included in responses

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1699999999
```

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

## Webhooks

Outgoing webhooks notify your systems of events:

- `talk.submitted` — New CFP submission
- `talk.accepted` — Talk accepted
- `talk.rejected` — Talk rejected
- `order.created` — New ticket order
- `order.paid` — Order payment confirmed
- `checkin.completed` — Attendee checked in

Webhook payloads include a signature for verification.
