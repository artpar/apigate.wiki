# Troubleshooting

Common issues and solutions for APIGate.

---

## Authentication Issues

### Invalid API Key

**Error**: `invalid_api_key` (401)

**Causes**:
- Key doesn't exist
- Key typo (check for extra spaces)
- Wrong key prefix

**Solutions**:
```bash
# Verify key exists
apigate api-keys list --user <user-id>

# Check key format starts with prefix
echo $API_KEY | grep "^ak_"
```

### Key Expired

**Error**: `key_expired` (401)

**Solution**:
```bash
# Check key expiration
apigate api-keys get <key-id>

# Create new key
apigate api-keys create --user <user-id> --name "New Key"
```

### Key Revoked

**Error**: `key_revoked` (401)

**Solution**: Create a new key. Revoked keys cannot be un-revoked.

### User Suspended

**Error**: `user_suspended` (403)

**Solution**:
```bash
# Check user status
apigate users get <user-id>

# Reactivate if appropriate
apigate users update <user-id> --status active
```

---

## Rate Limiting Issues

### Rate Limited

**Error**: `rate_limited` (429)

**Check headers**:
```
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 2024-01-15T10:30:00Z
Retry-After: 30
```

**Solutions**:
1. Wait for `Retry-After` seconds
2. Upgrade to higher plan
3. Implement exponential backoff

```bash
# Check user's plan rate limit
apigate plans get <plan-id>
```

### Quota Exceeded

**Error**: `quota_exceeded` (429)

**Check headers**:
```
X-Quota-Used: 10000
X-Quota-Limit: 10000
X-Quota-Reset: 2024-02-01T00:00:00Z
```

**Solutions**:
1. Wait for monthly reset
2. Upgrade plan
3. Contact for quota increase

```bash
# Check user's current usage
apigate usage get --user <user-id>
```

---

## Upstream Issues

### Upstream Error

**Error**: `upstream_error` (502)

**Causes**:
- Upstream service down
- Network connectivity issue
- Timeout

**Solutions**:
```bash
# Check upstream health
apigate upstreams health <upstream-id>

# Test upstream directly
curl -v https://upstream.example.com/health

# Check logs
apigate logs --filter upstream
```

### Timeout

**Error**: Connection timeout to upstream

**Solutions**:
```bash
# Increase timeout
apigate upstreams update <id> --timeout 60s

# Check upstream response times
apigate upstreams health <upstream-id> --verbose
```

---

## TLS/Certificate Issues

### Certificate Not Found

**Error**: `no certificate found for domain`

**Solutions**:
```bash
# List certificates
apigate certificates list

# Obtain new certificate
apigate certificates obtain --domain api.example.com
```

### ACME Challenge Failed

**Error**: `ACME challenge failed`

**Causes**:
- DNS not pointing to server
- Port 80 blocked
- `.well-known/acme-challenge/` blocked

**Solutions**:
1. Verify DNS: `dig api.example.com`
2. Check port 80 is open
3. Ensure no proxy blocks `/.well-known/`

### Certificate Expired

**Error**: `certificate has expired`

**Solutions**:
```bash
# Force renewal
apigate certificates renew --domain api.example.com --force

# Check expiring certs
apigate certificates expiring --days 7
```

---

## OAuth Issues

### Redirect URI Mismatch

**Error**: `redirect_uri_mismatch`

**Solution**: Ensure callback URL matches exactly:
```
https://your-domain.com/auth/oauth/{provider}/callback
```

Must match in:
- OAuth provider settings (Google/GitHub console)
- APIGate configuration

### State Mismatch

**Error**: `invalid_state`

**Causes**:
- Flow took longer than 10 minutes
- Cookies disabled
- Multiple tabs/sessions

**Solutions**:
- Complete OAuth flow within 10 minutes
- Enable cookies in browser
- Use single tab for login

### Missing Email

**Problem**: User created without email

**Solution**: Ensure OAuth app requests email scope:
- Google: `openid email profile`
- GitHub: `user:email`

---

## Database Issues

### Database Locked (SQLite)

**Error**: `database is locked`

**Solutions**:
```bash
# Enable WAL mode
DATABASE_SQLITE_WAL=true

# Increase busy timeout
DATABASE_SQLITE_BUSY_TIMEOUT=10000
```

### Migration Failed

**Error**: `migration failed`

**Solutions**:
```bash
# Check migration status
apigate migrate status

# Run with verbose output
apigate migrate up --verbose

# If stuck, check for locks
lsof | grep apigate.db
```

### Connection Refused (PostgreSQL)

**Error**: `connection refused`

**Solutions**:
1. Check PostgreSQL is running
2. Verify connection string
3. Check firewall allows connection
4. Verify user permissions

---

## Performance Issues

### Slow Responses

**Causes**:
- Slow upstream
- Database queries
- Rate limit checks

**Solutions**:
```bash
# Check upstream latency
apigate upstreams health <id> --verbose

# Enable request logging
APIGATE_LOG_LEVEL=debug

# Check database performance
apigate doctor --database
```

### High Memory Usage

**Solutions**:
- Reduce connection pool size
- Enable request body limits
- Check for memory leaks in transforms

### High CPU

**Solutions**:
- Check transform expressions for complexity
- Reduce regex-based route matching
- Scale horizontally

---

## Webhook Issues

### Webhook Not Delivered

**Check delivery status**:
```bash
apigate webhook-deliveries list --webhook <webhook-id>
```

**Common causes**:
- Endpoint unreachable
- SSL certificate issues
- Signature verification failing

### Signature Verification Failed

Ensure you're using the correct secret:
```bash
apigate webhooks get <webhook-id>
```

Verify signature calculation:
```python
import hmac
import hashlib

expected = hmac.new(
    secret.encode(),
    (timestamp + "." + body).encode(),
    hashlib.sha256
).hexdigest()
```

---

## Admin UI Issues

### Can't Access Admin UI

**Causes**:
- Admin port not exposed
- Firewall blocking
- No admin users exist

**Solutions**:
```bash
# Check admin port
curl http://localhost:9090/admin/health

# Create admin user if needed
apigate admin create --email admin@example.com
```

### Session Expired

**Solution**: Login again. Sessions expire after configured timeout.

---

## Diagnostic Commands

```bash
# Overall health check
apigate doctor

# Test all providers
apigate providers test

# Check specific provider
apigate providers test --payment
apigate providers test --email

# View recent logs
apigate logs --tail 100

# Filter logs by component
apigate logs --filter proxy
apigate logs --filter oauth
apigate logs --filter webhook
```

---

## Getting Help

1. Check logs: `apigate logs --tail 100`
2. Run diagnostics: `apigate doctor`
3. Review this page for common issues
4. Check [GitHub Issues](https://github.com/artpar/apigate/issues)
5. Open new issue with:
   - APIGate version
   - Error message
   - Relevant logs
   - Steps to reproduce

---

## See Also

- [[Configuration]] - Configuration reference
- [[Error-Codes]] - Error code reference
- [[FAQ]] - Frequently asked questions
