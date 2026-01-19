# Notifications

APIGate sends notifications for important events via multiple channels.

---

## Overview

Notifications alert you to:
- Quota warnings (80%, 100%)
- Payment failures
- Certificate expiration
- System errors
- Webhook delivery failures

---

## Notification Channels

### Slack

```bash
NOTIFICATION_PROVIDER=slack
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx
SLACK_CHANNEL=#api-alerts
```

### Webhook

Generic HTTP webhook:

```bash
NOTIFICATION_PROVIDER=webhook
NOTIFICATION_WEBHOOK_URL=https://example.com/notifications
NOTIFICATION_WEBHOOK_SECRET=xxx
```

### Log (Development)

Log notifications to console:

```bash
NOTIFICATION_PROVIDER=log
```

---

## Event Types

### Quota Events

| Event | Trigger |
|-------|---------|
| `quota.warning` | 80% of monthly quota used |
| `quota.exceeded` | 100% of quota reached |

### Payment Events

| Event | Trigger |
|-------|---------|
| `payment.failed` | Subscription payment failed |
| `payment.succeeded` | Payment processed |

### Certificate Events

| Event | Trigger |
|-------|---------|
| `certificate.expiring` | Cert expires in < 7 days |
| `certificate.renewed` | Cert successfully renewed |
| `certificate.failed` | Renewal failed |

### System Events

| Event | Trigger |
|-------|---------|
| `upstream.unhealthy` | Upstream health check failed |
| `provider.error` | Payment/email provider error |

---

## Configuration

### Enable Events

```bash
# Enable specific notification events
apigate settings set notification.events "quota.warning,quota.exceeded,payment.failed"

# Enable all events
apigate settings set notification.events "*"
```

### Slack Configuration

```bash
apigate settings set notification.provider slack
apigate settings set notification.slack.webhook_url "https://hooks.slack.com/..."
apigate settings set notification.slack.channel "#api-alerts"
```

---

## Notification Format

### Slack

```json
{
  "channel": "#api-alerts",
  "text": "Quota Warning",
  "attachments": [{
    "color": "warning",
    "fields": [
      {"title": "User", "value": "user@example.com"},
      {"title": "Usage", "value": "8,000 / 10,000 (80%)"}
    ]
  }]
}
```

### Webhook

```json
{
  "event": "quota.warning",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "user_id": "usr_abc123",
    "email": "user@example.com",
    "usage": 8000,
    "limit": 10000,
    "percentage": 80
  }
}
```

---

## See Also

- [[Webhooks]] - Outbound webhooks
- [[Quotas]] - Quota configuration
- [[Email-Configuration]] - Email notifications
- [[Providers]] - Notification providers
