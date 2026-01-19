# Frequently Asked Questions

Common questions about APIGate.

---

## General

### What is APIGate?

APIGate is a self-hosted API gateway that adds authentication, rate limiting, usage tracking, and billing to any API.

### What are the system requirements?

- **Minimum**: 512MB RAM, 1 CPU, 1GB disk
- **Recommended**: 2GB RAM, 2 CPU, 10GB disk
- **OS**: Linux, macOS, Windows (Docker recommended)

### Is APIGate free?

Yes, APIGate is open source and free to self-host.

---

## Installation

### How do I install APIGate?

Several options:

```bash
# Docker (recommended)
docker run -p 8080:8080 -p 9090:9090 artpar/apigate

# Binary
curl -L https://github.com/artpar/apigate/releases/latest/download/apigate-linux-amd64 -o apigate
chmod +x apigate
./apigate serve

# From source
git clone https://github.com/artpar/apigate
cd apigate
make build
./apigate serve
```

See [[Installation]] for details.

### What database does APIGate use?

SQLite by default (zero configuration). PostgreSQL supported for production/multi-instance deployments.

### Can I run multiple instances?

Yes, with PostgreSQL or Redis for shared state. SQLite is single-instance only.

---

## API Keys

### How are API keys secured?

Keys are hashed with bcrypt before storage. Only the hash is stored—the original key cannot be recovered.

### Can I see an API key after creation?

No. Keys are shown only once at creation. If lost, create a new key.

### How do I rotate API keys?

1. Create new key
2. Update your application
3. Revoke old key

```bash
apigate api-keys create --user <id> --name "New Key"
apigate api-keys revoke <old-key-id>
```

### Can API keys have different permissions?

Yes, use scopes:

```bash
apigate api-keys create --user <id> --scopes "read,write"
```

---

## Rate Limiting

### How does rate limiting work?

Token bucket algorithm. Each user gets tokens based on their plan's `rate_limit_per_minute`. Tokens refill continuously.

### Can I disable rate limiting?

Set a very high limit or use unlimited plan:

```bash
apigate plans update <id> --rate-limit 1000000
```

### Is rate limiting per key or per user?

Per API key by default. Can be configured per user.

---

## Plans & Billing

### How do I create a free plan?

```bash
apigate plans create \
  --name "Free" \
  --rate-limit 60 \
  --requests-per-month 1000 \
  --price-monthly 0 \
  --is-default true
```

### How do I integrate with Stripe?

1. Get Stripe API keys
2. Configure in APIGate:
```bash
apigate settings set payment.provider stripe
apigate settings set payment.stripe.api_key "sk_xxx"
```
3. Link plans to Stripe prices

See [[Payment-Stripe]] for details.

### Can I have usage-based billing?

Yes. Use `metering_expr` on routes to calculate costs:

```yaml
metering_expr: "respBody.tokens_used"
```

---

## Routes & Upstreams

### Can I route to multiple backends?

Yes. Create multiple upstreams and routes:

```bash
apigate upstreams create --name "Users API" --url "http://users:8080"
apigate upstreams create --name "Orders API" --url "http://orders:8080"

apigate routes create --path "/users/*" --upstream users-api
apigate routes create --path "/orders/*" --upstream orders-api
```

### How do I rewrite paths?

Use `path_rewrite` expression:

```bash
apigate routes update <id> --path-rewrite "'/' + pathParams.id"
```

### Can I transform requests/responses?

Yes. See [[Transformations]].

---

## Security

### How do I enable HTTPS?

Option 1: ACME (automatic):
```bash
TLS_ACME_ENABLED=true
TLS_ACME_EMAIL=admin@example.com
```

Option 2: Manual certificates:
```bash
apigate certificates create \
  --domain api.example.com \
  --cert-pem cert.pem \
  --key-pem key.pem
```

### How do I secure the admin UI?

1. Restrict admin port to internal network
2. Use strong admin passwords
3. Enable HTTPS
4. Set up firewall rules

### Are passwords encrypted?

Yes. Passwords are bcrypt hashed. Sensitive data (API keys, certificates, OAuth tokens) is encrypted at rest.

---

## OAuth

### Which OAuth providers are supported?

- Google
- GitHub
- Any OpenID Connect provider

### How do I enable "Sign in with Google"?

1. Create OAuth credentials in Google Cloud Console
2. Configure in APIGate:
```bash
apigate settings set oauth.google.enabled true
apigate settings set oauth.google.client_id "xxx"
apigate settings set oauth.google.client_secret "xxx"
```

See [[OAuth]] for details.

---

## Groups/Teams

### Can users share API keys?

Yes, via Groups. Create a group and add members:

```bash
apigate groups create --name "Acme Corp" --owner <user-id>
apigate groups add-member <group-id> --user <user-id> --role member
```

Group API keys are shared by all members.

### What roles are available?

- **Owner** - Full control, billing
- **Admin** - Manage members and keys
- **Member** - Use API keys, view usage

---

## Troubleshooting

### Why am I getting 429 errors?

Rate limit or quota exceeded. Check headers:
- `X-RateLimit-Remaining` - Rate limit tokens left
- `X-Quota-Used` / `X-Quota-Limit` - Monthly quota

### Why am I getting 502 errors?

Upstream service unavailable. Check:
```bash
apigate upstreams health <id>
curl -v <upstream-url>/health
```

### How do I view logs?

```bash
apigate logs --tail 100
apigate logs --filter proxy
```

See [[Troubleshooting]] for more.

---

## Performance

### How many requests can APIGate handle?

Depends on hardware, but typically:
- Single instance: 10,000+ req/sec
- With Redis: 50,000+ req/sec

### How do I scale APIGate?

1. Use PostgreSQL for database
2. Use Redis for rate limiting
3. Run multiple instances behind load balancer

---

## Customization

### Can I customize the customer portal?

Yes. See [[Customer-Portal]] for branding options.

### Can I add custom fields to users?

Not directly in schema, but you can:
1. Use the `metadata` pattern via settings
2. Store in separate table via custom module

### Can I write custom plugins?

Currently no plugin system. Contribute via pull requests.

---

## See Also

- [[Quick-Start]] - Getting started
- [[Troubleshooting]] - Problem solving
- [[Configuration]] - All settings
