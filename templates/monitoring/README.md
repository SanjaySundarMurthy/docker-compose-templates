# Monitoring Stack Template

Full observability stack with metrics, logs, dashboards, and alerting.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| prometheus | prom/prometheus:v2.50.0 | 9090 | Metrics collection & storage |
| grafana | grafana/grafana:10.3.0 | 3000 | Dashboards & visualization |
| alertmanager | prom/alertmanager:v0.27.0 | 9093 | Alert routing & notification |
| loki | grafana/loki:2.9.4 | 3100 | Log aggregation |
| promtail | grafana/promtail:2.9.4 | — | Log collection agent |

## Quick Start

```bash
mkdir -p secrets && echo "admin" > secrets/grafana_password.txt
docker compose up -d
```

- Grafana: http://localhost:3000 (admin / file secret)
- Prometheus: http://localhost:9090
- AlertManager: http://localhost:9093
