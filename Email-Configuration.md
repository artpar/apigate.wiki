# Email Configuration

APIGate sends emails for user notifications, invitations, and alerts.

---

## Providers

### SMTP

Standard email via any SMTP server:

```bash
EMAIL_PROVIDER=smtp
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=apigate@example.com
SMTP_PASSWORD=xxx
SMTP_FROM=noreply@example.com
SMTP_FROM_NAME="APIGate"
SMTP_TLS=true
```

### SendGrid

Email via SendGrid API:

```bash
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=SG.xxx
SENDGRID_FROM=noreply@example.com
SENDGRID_FROM_NAME="APIGate"
```

### Log (Development)

Logs emails to console instead of sending:

```bash
EMAIL_PROVIDER=log
```

---

## Email Types

### Transactional Emails

| Email | Trigger | Template |
|-------|---------|----------|
| Welcome | User registration | `welcome.html` |
| Password Reset | Reset request | `password-reset.html` |
| Email Verification | Registration | `verify-email.html` |
| Group Invitation | Invite sent | `group-invite.html` |
| API Key Created | Key generation | `api-key-created.html` |

### Notification Emails

| Email | Trigger | Template |
|-------|---------|----------|
| Quota Warning | 80% usage | `quota-warning.html` |
| Quota Exceeded | 100% usage | `quota-exceeded.html` |
| Payment Failed | Charge failure | `payment-failed.html` |
| Plan Changed | Upgrade/downgrade | `plan-changed.html` |

---

## Template Customization

### Template Location

Templates are in `templates/email/`:

```
templates/email/
├── base.html
├── welcome.html
├── password-reset.html
├── verify-email.html
├── group-invite.html
├── quota-warning.html
└── ...
```

### Template Variables

Available in all templates:

| Variable | Description |
|----------|-------------|
| `{{.User.Name}}` | User's name |
| `{{.User.Email}}` | User's email |
| `{{.AppName}}` | Application name |
| `{{.AppURL}}` | Application URL |
| `{{.SupportEmail}}` | Support email |
| `{{.Year}}` | Current year |

### Custom Templates

Override default templates:

```bash
# Set custom template directory
EMAIL_TEMPLATE_DIR=/path/to/templates
```

---

## Testing Email

### Send Test Email

```bash
apigate email test --to admin@example.com
```

### Preview Templates

```bash
# Preview welcome email
apigate email preview welcome --user user@example.com
```

### Log Provider

For development, use the log provider to see emails in console:

```bash
EMAIL_PROVIDER=log
```

---

## Common SMTP Configurations

### Gmail

```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=app-password  # Use App Password, not regular password
SMTP_TLS=true
```

### Amazon SES

```bash
SMTP_HOST=email-smtp.us-east-1.amazonaws.com
SMTP_PORT=587
SMTP_USERNAME=AKIA...
SMTP_PASSWORD=xxx
SMTP_TLS=true
```

### Mailgun

```bash
SMTP_HOST=smtp.mailgun.org
SMTP_PORT=587
SMTP_USERNAME=postmaster@your-domain.mailgun.org
SMTP_PASSWORD=xxx
SMTP_TLS=true
```

### Postmark

```bash
SMTP_HOST=smtp.postmarkapp.com
SMTP_PORT=587
SMTP_USERNAME=your-server-token
SMTP_PASSWORD=your-server-token
SMTP_TLS=true
```

---

## Troubleshooting

### Emails Not Sending

1. Check provider configuration:
```bash
apigate providers test --email
```

2. Check logs for errors:
```bash
apigate logs --filter email
```

3. Verify SMTP credentials

### Emails Going to Spam

- Configure SPF, DKIM, and DMARC records
- Use a reputable SMTP provider
- Avoid spam trigger words
- Include unsubscribe link

### Connection Timeout

```bash
# Increase timeout
SMTP_TIMEOUT=30s

# Check firewall allows outbound port 587
```

---

## See Also

- [[Configuration]] - Full configuration reference
- [[Providers]] - Provider overview
- [[Notifications]] - Notification system
