# Admin Invites

Admin access in APIGate is managed through an invite system for security.

---

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Admin Invite Flow                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. Existing admin creates invite                          │
│      apigate admin invite --email new@example.com           │
│                     │                                       │
│                     ▼                                       │
│   2. Invite email sent with secure link                     │
│      https://api.example.com/admin/accept?token=xxx         │
│                     │                                       │
│                     ▼                                       │
│   3. New admin clicks link, sets password                   │
│                     │                                       │
│                     ▼                                       │
│   4. Invite consumed, admin account active                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## First Admin

During initial setup, the first user is automatically granted admin access:

```bash
# First run setup
apigate serve

# Visit setup page
open http://localhost:9090/admin/setup

# Create first admin account
```

---

## Creating Invites

### CLI

```bash
# Invite new admin
apigate admin invite --email newadmin@example.com

# With custom expiration (default: 7 days)
apigate admin invite --email admin@example.com --expires 24h
```

### Admin UI

1. Go to **Settings** > **Team**
2. Click **Invite Admin**
3. Enter email address
4. Click **Send Invite**

### API

```bash
curl -X POST http://localhost:9090/admin/invites \
  -H "Content-Type: application/json" \
  -d '{"email": "newadmin@example.com"}'
```

---

## Invite Properties

| Property | Description |
|----------|-------------|
| `email` | Invitee email address |
| `token` | Secure random token |
| `invited_by` | Admin who created invite |
| `expires_at` | Expiration time |
| `accepted_at` | When accepted (null if pending) |

---

## Managing Invites

### List Pending Invites

```bash
apigate admin invites list
```

### Revoke Invite

```bash
apigate admin invites revoke <invite-id>
```

### Resend Invite

```bash
apigate admin invites resend <invite-id>
```

---

## Security

- Invites expire after configured time (default: 7 days)
- Tokens are cryptographically random
- Each invite can only be used once
- Revoking an invite immediately invalidates it

---

## Configuration

```bash
# Invite expiration
ADMIN_INVITE_EXPIRY=168h  # 7 days

# Email settings for invite delivery
EMAIL_PROVIDER=smtp
SMTP_HOST=smtp.example.com
# ... see Email-Configuration
```

---

## Removing Admin Access

To remove admin access from a user:

```bash
apigate admin remove <user-id>
```

This removes admin privileges but keeps the user account.

---

## See Also

- [[Authentication]] - Authentication overview
- [[Security]] - Security best practices
- [[Email-Configuration]] - Email setup for invites
