# Settings Module

The settings module provides global application configuration for integrations, email, and payment processing.

## Overview

- **SMTP Configuration** — Email delivery settings
- **Stripe Configuration** — Payment processing settings
- **Slack Configuration** — Team notifications
- **Discord Configuration** — Team notifications
- **Integrations Dashboard** — Overview of all third-party services

## Routes

| Route | Description |
|-------|-------------|
| `/admin/settings` | SMTP configuration |
| `/admin/settings/integrations` | Integrations dashboard |
| `/admin/settings/stripe` | Stripe configuration |
| `/admin/settings/discord` | Discord configuration |

## Integrations Dashboard

The dashboard provides a unified view of all service connections.

### Features

- **Summary Statistics** — Count of connected, not configured, and error states
- **Integration Cards** — Visual cards for each integration with status
- **Quick Configuration** — Direct links to configure each integration
- **Status Details** — Host, port, mode information

### Supported Integrations

| Integration | Description | Status |
|-------------|-------------|--------|
| SMTP | Email delivery | Available |
| Stripe | Payment processing | Available |
| Slack | Team notifications | Available |
| Discord | Team notifications | Available |
| Webhooks | External notifications | Available |

### Status Types

| Status | Description |
|--------|-------------|
| `connected` | Configured and working |
| `not_configured` | Needs configuration |
| `error` | Has a problem |

## SMTP Configuration

Email settings for sending notifications, invitations, and confirmations.

### Settings

| Field | Default |
|-------|---------|
| `smtpHost` | localhost |
| `smtpPort` | 1025 |
| `smtpUser` | (empty) |
| `smtpPass` | (empty) |
| `smtpFrom` | noreply@open-event-orchestrator.local |
| `smtpEnabled` | true |

### Common Ports

| Port | Protocol |
|------|----------|
| 25 | SMTP (unencrypted) |
| 465 | SMTP over SSL |
| 587 | SMTP with STARTTLS |
| 1025 | Mailpit (local dev) |

### Test Email

Send a test email to verify configuration:
1. Enter recipient email
2. Click "Send Test"
3. Check for success or error

## Stripe Configuration

Payment processing settings for ticket sales.

### Settings

| Field | Description |
|-------|-------------|
| `stripeSecretKey` | Server-side API key (sk_test_* or sk_live_*) |
| `stripePublishableKey` | Client-side API key (pk_test_* or pk_live_*) |
| `stripeWebhookSecret` | Webhook signature (whsec_*) |
| `stripeEnabled` | Enable/disable payments |

### Mode Detection

Mode is detected from key prefix:
- `sk_test_*` → Test mode
- `sk_live_*` → Live mode

### Validation

- Keys must match expected prefix
- Secret and publishable keys must be same mode
- Test connection verifies API access

### Test Connection

1. Save your secret key
2. Click "Test Connection"
3. On success: shows Stripe account name
4. On failure: shows error message

### Webhook Endpoint

Configure in Stripe dashboard:
```
https://your-domain.com/api/billing/webhook
```

Required events:
- `checkout.session.completed`
- `checkout.session.expired`
- `charge.refunded`

## Slack Configuration

Team notification settings.

### Settings

| Field | Default |
|-------|---------|
| `slackWebhookUrl` | (empty) |
| `slackEnabled` | false |
| `slackDefaultChannel` | #general |

### Setup

1. Create incoming webhook in Slack
2. Copy webhook URL
3. Paste in settings and enable

## Discord Configuration

Team notification settings for Discord servers.

### Settings

| Field | Default |
|-------|---------|
| `discordWebhookUrl` | (empty) |
| `discordEnabled` | false |
| `discordBotUsername` | Open Event Orchestrator |

### Supported Notifications

| Event | Description |
|-------|-------------|
| `order.paid` | New ticket order completed |
| `order.refunded` | Order refunded |
| `ticket.checked_in` | Attendee checked in |
| `talk.submitted` | New CFP submission |
| `talk.status_changed` | Talk accepted/rejected |
| `member.invited` | Team member invited |
| `member.joined` | Team member joined |
| `sponsor.confirmed` | Sponsor confirmed |
| `schedule.published` | Schedule published |
| `campaign.sent` | Email campaign sent |

### Setup

1. Create a webhook in your Discord server (Server Settings > Integrations > Webhooks)
2. Copy the webhook URL
3. Paste in settings at `/admin/settings/discord`
4. Optionally customize the bot username
5. Test connection and enable

### Discord Embeds

Notifications use Discord rich embeds with:
- Color-coded by event type (green for success, red for errors)
- Event details in fields
- Timestamps
- Links to relevant admin pages

## API Reference

### Settings Service

```typescript
import {
  getSmtpSettings,
  saveSmtpSettings,
  getStripeSettings,
  saveStripeSettings,
  testStripeConnection,
  getSlackSettings,
  saveSlackSettings
} from '$lib/server/app-settings'

// Get SMTP settings
const smtp = await getSmtpSettings(pb)

// Save SMTP settings
await saveSmtpSettings(pb, {
  smtpHost: 'smtp.example.com',
  smtpPort: 587,
  smtpUser: 'user',
  smtpPass: 'pass',
  smtpFrom: 'noreply@example.com',
  smtpEnabled: true
})

// Test Stripe connection
const result = await testStripeConnection('sk_test_xxx')
if (result.success) {
  console.log(result.message, result.accountId)
}
```

### Integration Service

```typescript
import {
  checkIntegrationStatus,
  getAllIntegrationStatuses,
  createIntegrationService
} from '$lib/server/integration-service'

// Check single integration
const smtp = await checkIntegrationStatus(pb, 'smtp')
console.log(smtp.status.status) // 'connected' | 'not_configured' | 'error'

// Get all integrations
const all = await getAllIntegrationStatuses(pb)
```

## Database Schema

### app_settings Collection

| Field | Type | Description |
|-------|------|-------------|
| smtpHost | text | SMTP server hostname |
| smtpPort | number | SMTP server port |
| smtpUser | text | SMTP username |
| smtpPass | text | SMTP password |
| smtpFrom | email | Sender email address |
| smtpEnabled | bool | Email enabled flag |
| stripeSecretKey | text | Stripe secret API key |
| stripePublishableKey | text | Stripe publishable API key |
| stripeWebhookSecret | text | Stripe webhook secret |
| stripeEnabled | bool | Stripe enabled flag |
| slackWebhookUrl | url | Slack webhook URL |
| slackEnabled | bool | Slack enabled flag |
| slackDefaultChannel | text | Default Slack channel |

## Security

### Key Storage

- All keys stored in database
- Never exposed in client-side code
- Masked display shows only prefix and last 4 characters

### Environment Variable Fallback

Stripe falls back to environment variables if not configured:
- `STRIPE_SECRET_KEY`
- `PUBLIC_STRIPE_PUBLISHABLE_KEY`
- `STRIPE_WEBHOOK_SECRET`

### Access Control

Settings pages require admin or organizer role.

## Related Pages

- [API Reference](API-Reference)
- [Billing](Billing)
- [CRM](CRM)
