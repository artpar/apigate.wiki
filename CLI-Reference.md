# CLI Reference

The `apigate` CLI provides commands for managing your API gateway.

---

## Global Options

```bash
apigate [command] [flags]

Global Flags:
  --config string   Config file (default: ./apigate.yaml)
  --data-dir string Data directory (default: ./data)
  --verbose         Enable verbose output
  --json            Output as JSON
  --help            Show help
```

---

## Server Commands

### Start Server

```bash
# Start with defaults
apigate serve

# Custom port
apigate serve --port 8080

# With admin UI
apigate serve --admin-port 9090
```

### Health Check

```bash
apigate health
```

---

## User Management

```bash
# List users
apigate users list
apigate users list --plan pro
apigate users list --status active

# Get user
apigate users get <id>
apigate users get --email user@example.com

# Create user
apigate users create \
  --email user@example.com \
  --name "John Doe" \
  --plan pro

# Update user
apigate users update <id> --plan enterprise
apigate users update <id> --status suspended

# Delete user
apigate users delete <id>
```

---

## Plan Management

```bash
# List plans
apigate plans list

# Get plan
apigate plans get <id>
apigate plans get --name "Pro"

# Create plan
apigate plans create \
  --name "Pro" \
  --rate-limit 1000 \
  --requests-per-month 100000 \
  --price-monthly 2900

# Update plan
apigate plans update <id> --rate-limit 2000

# Delete plan
apigate plans delete <id>
```

---

## API Key Management

```bash
# List API keys
apigate api-keys list
apigate api-keys list --user <user-id>

# Get API key
apigate api-keys get <id>

# Create API key
apigate api-keys create \
  --user <user-id> \
  --name "Production Key" \
  --scopes "read,write"

# Revoke API key
apigate api-keys revoke <id>

# Delete API key
apigate api-keys delete <id>
```

---

## Route Management

```bash
# List routes
apigate routes list

# Get route
apigate routes get <id>

# Create route
apigate routes create \
  --path "/api/v1/*" \
  --upstream <upstream-id> \
  --methods "GET,POST"

# Update route
apigate routes update <id> --rate-limit 100

# Delete route
apigate routes delete <id>
```

---

## Upstream Management

```bash
# List upstreams
apigate upstreams list

# Get upstream
apigate upstreams get <id>

# Create upstream
apigate upstreams create \
  --name "Backend API" \
  --url "https://api.backend.com"

# Health check
apigate upstreams health <id>

# Delete upstream
apigate upstreams delete <id>
```

---

## Group Management

```bash
# List groups
apigate groups list

# Get group
apigate groups get <id>

# Create group
apigate groups create \
  --name "Acme Corp" \
  --owner <user-id>

# Add member
apigate groups add-member <group-id> \
  --user <user-id> \
  --role admin

# Remove member
apigate groups remove-member <group-id> --user <user-id>

# Invite user
apigate groups invite <group-id> \
  --email newuser@example.com \
  --role member
```

---

## Certificate Management

```bash
# List certificates
apigate certificates list

# Obtain via ACME
apigate certificates obtain --domain api.example.com

# Upload manual certificate
apigate certificates create \
  --domain api.example.com \
  --cert-pem /path/to/cert.pem \
  --key-pem /path/to/key.pem

# Renew certificate
apigate certificates renew <id>
apigate certificates renew --domain api.example.com

# Check expiring
apigate certificates expiring --days 30

# Revoke
apigate certificates revoke <id> --reason "Key compromised"
```

---

## Settings

```bash
# Get setting
apigate settings get <key>

# Set setting
apigate settings set <key> <value>

# List all settings
apigate settings list

# Examples
apigate settings set payment.provider stripe
apigate settings set oauth.google.enabled true
```

---

## Database Commands

```bash
# Run migrations
apigate migrate up

# Rollback
apigate migrate down

# Migration status
apigate migrate status

# Seed data
apigate seed
```

---

## Provider Commands

```bash
# Test providers
apigate providers test
apigate providers test --payment
apigate providers test --email
apigate providers test --cache

# List provider mappings
apigate provider-mappings list --provider stripe

# Lookup mapping
apigate provider-mappings lookup stripe user <user-id>
```

---

## Utility Commands

```bash
# Generate API key
apigate generate api-key

# Hash password
apigate hash-password

# Validate config
apigate config validate

# Export data
apigate export --format json > backup.json

# Import data
apigate import < backup.json
```

---

## Output Formats

### JSON Output

```bash
apigate users list --json
```

### Table Output (Default)

```bash
apigate users list
```

### Quiet Mode

```bash
# Only output IDs
apigate users list --quiet
```

---

## Environment Variables

All settings can be configured via environment variables:

```bash
# Server
APIGATE_PORT=8080
APIGATE_ADMIN_PORT=9090

# Database
DATABASE_URL=postgres://...
DATA_DIR=./data

# Payment
PAYMENT_PROVIDER=stripe
STRIPE_API_KEY=sk_xxx

# See Configuration page for full list
```

---

## See Also

- [[Configuration]] - Full configuration reference
- [[Quick-Start]] - Getting started guide
- [[Installation]] - Installation options
