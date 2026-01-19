# Database Setup

APIGate uses SQLite by default, with support for PostgreSQL in production deployments.

---

## SQLite (Default)

SQLite requires no setup and is perfect for development and small deployments.

```bash
# Default location
DATA_DIR=./data

# Database file created at:
# ./data/apigate.db
```

### Benefits
- Zero configuration
- Single file database
- Easy backups (copy the file)
- Great for single-instance deployments

### Limitations
- Single writer at a time
- Not suitable for multi-instance deployments
- Limited concurrent connections

---

## PostgreSQL (Production)

For production multi-instance deployments:

```bash
# Environment variables
DATABASE_URL=postgres://user:pass@localhost:5432/apigate
DATABASE_POOL_SIZE=20
DATABASE_SSL_MODE=require
```

### Setup

1. Create database:
```sql
CREATE DATABASE apigate;
CREATE USER apigate WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE apigate TO apigate;
```

2. Configure APIGate:
```bash
apigate settings set database.url "postgres://apigate:pass@localhost:5432/apigate"
```

3. Run migrations:
```bash
apigate migrate up
```

---

## Migrations

APIGate manages schema migrations automatically.

### View Migration Status

```bash
apigate migrate status
```

### Run Pending Migrations

```bash
apigate migrate up
```

### Rollback

```bash
# Rollback last migration
apigate migrate down

# Rollback to specific version
apigate migrate down --to 15
```

### Migration Files

Located in `adapters/sqlite/migrations/`:

```
001_initial.sql
002_users.sql
003_plans.sql
...
018_groups.sql
019_oauth.sql
020_certificates.sql
```

---

## Backup & Restore

### SQLite

```bash
# Backup
cp ./data/apigate.db ./backups/apigate-$(date +%Y%m%d).db

# Restore
cp ./backups/apigate-20240115.db ./data/apigate.db
```

### PostgreSQL

```bash
# Backup
pg_dump apigate > backup.sql

# Restore
psql apigate < backup.sql
```

---

## Connection Pooling

### SQLite

SQLite uses a single connection with WAL mode for better concurrency:

```bash
DATABASE_SQLITE_WAL=true
DATABASE_SQLITE_BUSY_TIMEOUT=5000
```

### PostgreSQL

```bash
DATABASE_POOL_SIZE=20
DATABASE_POOL_MAX_IDLE=5
DATABASE_POOL_MAX_LIFETIME=1h
```

---

## Performance Tuning

### SQLite

```bash
# Enable WAL mode (default)
DATABASE_SQLITE_WAL=true

# Increase cache size (KB)
DATABASE_SQLITE_CACHE_SIZE=64000

# Synchronous mode (NORMAL is safe for most cases)
DATABASE_SQLITE_SYNCHRONOUS=NORMAL
```

### PostgreSQL

```bash
# Increase pool size for high concurrency
DATABASE_POOL_SIZE=50

# Enable prepared statements
DATABASE_PREPARED_STATEMENTS=true
```

---

## Troubleshooting

### Database Locked (SQLite)

**Error**: `database is locked`

**Solution**:
- Enable WAL mode: `DATABASE_SQLITE_WAL=true`
- Increase busy timeout: `DATABASE_SQLITE_BUSY_TIMEOUT=10000`
- Check for long-running transactions

### Connection Refused (PostgreSQL)

**Error**: `connection refused`

**Solution**:
- Verify PostgreSQL is running
- Check host/port in connection string
- Verify firewall allows connections

### Migration Failed

**Error**: `migration failed`

**Solution**:
```bash
# Check migration status
apigate migrate status

# View migration logs
apigate migrate up --verbose
```

---

## See Also

- [[Installation]] - Initial setup
- [[Configuration]] - Full configuration reference
- [[Tutorial-Production]] - Production deployment
