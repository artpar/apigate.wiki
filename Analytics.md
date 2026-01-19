# Analytics

APIGate provides built-in analytics for API usage and performance monitoring.

---

## Overview

Analytics tracks:
- Request volume and trends
- Response times and latency
- Error rates by endpoint
- Usage by user/plan
- Top consumers

---

## Viewing Analytics

### Admin Dashboard

Access at `/admin/analytics`:
- Real-time request graphs
- Usage heatmaps
- Error rate trends
- Top users/endpoints

### CLI

```bash
# Usage summary
apigate analytics summary

# Usage by user
apigate analytics users --top 10

# Usage by endpoint
apigate analytics endpoints --top 10

# Error breakdown
apigate analytics errors --days 7
```

### API

```bash
# Get analytics data
curl http://localhost:9090/admin/analytics/summary

# Usage over time
curl http://localhost:9090/admin/analytics/timeseries?period=7d
```

---

## Metrics

### Request Metrics

| Metric | Description |
|--------|-------------|
| `requests_total` | Total requests |
| `requests_success` | Successful requests (2xx) |
| `requests_error` | Error responses (4xx, 5xx) |
| `latency_p50` | Median latency |
| `latency_p95` | 95th percentile latency |
| `latency_p99` | 99th percentile latency |

### Usage Metrics

| Metric | Description |
|--------|-------------|
| `usage_by_user` | Requests per user |
| `usage_by_plan` | Requests per plan |
| `usage_by_endpoint` | Requests per path |
| `quota_usage` | Quota consumption |

---

## Prometheus Integration

Export metrics for Prometheus:

```bash
# Enable metrics endpoint
METRICS_ENABLED=true
METRICS_PATH=/metrics
```

Access at `http://localhost:8080/metrics`

### Available Metrics

```prometheus
# Request metrics
apigate_requests_total{method="GET", path="/api/users", status="200"}
apigate_request_duration_seconds{method="GET", path="/api/users"}

# Rate limiting
apigate_ratelimit_remaining{user_id="usr_xxx"}
apigate_ratelimit_blocked_total

# Quota
apigate_quota_usage{user_id="usr_xxx"}
apigate_quota_limit{user_id="usr_xxx"}

# Upstream health
apigate_upstream_health{upstream_id="xxx"}
apigate_upstream_latency_seconds{upstream_id="xxx"}
```

### Grafana Dashboard

Import the provided Grafana dashboard for visualization.

---

## Data Retention

Analytics data retention is configurable:

```bash
# Keep detailed data for 30 days
ANALYTICS_RETENTION_DETAILED=30d

# Keep aggregated data for 1 year
ANALYTICS_RETENTION_AGGREGATED=365d
```

---

## Export

Export analytics data:

```bash
# CSV export
apigate analytics export --format csv --output usage.csv

# JSON export
apigate analytics export --format json --output usage.json

# Date range
apigate analytics export --from 2024-01-01 --to 2024-01-31
```

---

## See Also

- [[Usage-Tracking]] - Usage recording
- [[Quotas]] - Quota management
- [[Rate-Limiting]] - Rate limit monitoring
