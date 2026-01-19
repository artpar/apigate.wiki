# Events

APIGate emits events for various actions that can trigger webhooks and notifications.

---

## Overview

Events are emitted when:
- Resources are created, updated, or deleted
- Authentication events occur
- Quota/rate limits are hit
- Payment events happen
- System events occur

---

## Event Types

### Resource Events

| Event | Trigger |
|-------|---------|
| `user.created` | New user registered |
| `user.updated` | User modified |
| `user.deleted` | User deleted |
| `api_key.created` | New API key created |
| `api_key.revoked` | API key revoked |
| `plan.created` | New plan created |
| `route.created` | New route created |
| `route.updated` | Route modified |
| `route.deleted` | Route deleted |

### Authentication Events

| Event | Trigger |
|-------|---------|
| `auth.login` | User logged in |
| `auth.logout` | User logged out |
| `auth.failed` | Login attempt failed |
| `oauth.linked` | OAuth identity linked |

### Limit Events

| Event | Trigger |
|-------|---------|
| `ratelimit.exceeded` | Rate limit hit |
| `quota.warning` | 80% quota used |
| `quota.exceeded` | Quota limit hit |

### Payment Events

| Event | Trigger |
|-------|---------|
| `subscription.created` | New subscription |
| `subscription.updated` | Plan changed |
| `subscription.cancelled` | Subscription ended |
| `invoice.paid` | Payment succeeded |
| `invoice.failed` | Payment failed |

### Certificate Events

| Event | Trigger |
|-------|---------|
| `certificate.created` | New cert added |
| `certificate.renewed` | Cert renewed |
| `certificate.expiring` | Cert expires soon |
| `certificate.revoked` | Cert revoked |

---

## Event Payload

All events include:

```json
{
  "event": "user.created",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "id": "usr_abc123",
    "email": "user@example.com"
  },
  "metadata": {
    "ip": "192.168.1.1",
    "user_agent": "Mozilla/5.0..."
  }
}
```

---

## Subscribing to Events

### Webhooks

Create webhook to receive events:

```bash
apigate webhooks create \
  --url "https://example.com/webhook" \
  --events "user.created,api_key.created"
```

See [[Webhooks]] for details.

### Notifications

Configure notifications for events:

```bash
apigate settings set notification.events "quota.warning,payment.failed"
```

See [[Notifications]] for details.

---

## Event Hooks

Module definitions can specify hooks:

```yaml
hooks:
  after_create:
    - emit: user.created
  after_update:
    - emit: user.updated
  after_delete:
    - emit: user.deleted
```

---

## See Also

- [[Webhooks]] - Webhook configuration
- [[Notifications]] - Notification setup
- [[Module-System]] - Event hooks in modules
