# Billing

APIGate integrates with payment providers to handle subscription billing.

---

## Overview

Billing in APIGate connects:
- **Plans** - Define pricing and limits
- **Payment Providers** - Handle actual payments
- **Usage Tracking** - Metered billing

```
┌─────────────────────────────────────────────────────────────┐
│                    Billing Flow                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Plan (APIGate)  ←→  Price (Provider)                     │
│        │                    │                              │
│        ▼                    ▼                              │
│   User subscribes    Payment processed                     │
│        │                    │                              │
│        ▼                    ▼                              │
│   Usage tracked      Invoice generated                     │
│        │                    │                              │
│        ▼                    ▼                              │
│   Quota enforced     Billing portal                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Payment Providers

APIGate supports multiple payment providers:

| Provider | Best For | Docs |
|----------|----------|------|
| **Stripe** | Full-featured billing | [[Payment-Stripe]] |
| **Paddle** | Tax compliance | [[Payment-Paddle]] |
| **LemonSqueezy** | Indie developers | [[Payment-LemonSqueezy]] |
| **Dummy** | Development/testing | [[Providers]] |

---

## Setting Up Billing

### 1. Choose Provider

```bash
apigate settings set payment.provider stripe
```

### 2. Configure Credentials

```bash
# Stripe example
apigate settings set payment.stripe.api_key "sk_xxx"
apigate settings set payment.stripe.webhook_secret "whsec_xxx"
```

### 3. Create Plans

```bash
apigate plans create \
  --name "Pro" \
  --rate-limit 1000 \
  --requests-per-month 100000 \
  --price-monthly 2900 \
  --stripe-price-id "price_xxx"
```

### 4. Set Up Webhooks

Configure webhook URL in provider dashboard:
```
https://your-domain.com/webhooks/{provider}
```

---

## Pricing Models

### Fixed Monthly

```bash
apigate plans create \
  --name "Pro" \
  --price-monthly 2900  # $29.00
```

### Usage-Based

```bash
apigate plans create \
  --name "Pay As You Go" \
  --price-monthly 0 \
  --overage-price 1  # $0.01 per request over quota
```

### Tiered

Create multiple plans with different limits:

```bash
apigate plans create --name "Free" --requests-per-month 1000 --price-monthly 0
apigate plans create --name "Pro" --requests-per-month 100000 --price-monthly 2900
apigate plans create --name "Enterprise" --requests-per-month -1 --price-monthly 29900  # -1 = unlimited
```

---

## Customer Portal

Users manage their billing through the customer portal:
- View current plan
- Upgrade/downgrade
- Update payment method
- View invoices
- Cancel subscription

Access at: `/portal/billing`

See [[Customer-Portal]] for customization.

---

## Webhooks

Payment events trigger webhooks:

| Event | Description |
|-------|-------------|
| `subscription.created` | New subscription started |
| `subscription.updated` | Plan changed |
| `subscription.cancelled` | Subscription ended |
| `invoice.paid` | Payment successful |
| `invoice.failed` | Payment failed |

See [[Webhooks]] for configuration.

---

## See Also

- [[Plans]] - Plan configuration
- [[Payment-Stripe]] - Stripe integration
- [[Payment-Paddle]] - Paddle integration
- [[Payment-LemonSqueezy]] - LemonSqueezy integration
- [[Usage-Tracking]] - Usage metering
- [[Customer-Portal]] - Portal customization
