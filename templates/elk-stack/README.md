# ELK Stack Template

Centralized logging with Elasticsearch, Logstash, Kibana, and Filebeat.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| elasticsearch | elasticsearch:8.12.0 | 9200 | Search & storage |
| logstash | logstash:8.12.0 | — | Log processing pipeline |
| kibana | kibana:8.12.0 | 5601 | Visualization & dashboards |
| filebeat | filebeat:8.12.0 | — | Log collection agent |

## Quick Start

```bash
cp .env.example .env
docker compose up -d
```

- Kibana: http://localhost:5601 (elastic / your-password)
- Elasticsearch: http://localhost:9200
