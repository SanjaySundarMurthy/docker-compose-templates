# Development Environment Template

Local development environment with common backing services.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| postgres | postgres:16-alpine | 5432 | Database |
| redis | redis:7-alpine | 6379 | Cache |
| mailhog | mailhog:v1.0.1 | 1025, 8025 | Email testing |
| minio | minio | 9000, 9001 | S3-compatible storage |
| adminer | adminer:4.8.1 | 8080 | Database admin UI |

## Quick Start

```bash
docker compose up -d
```

- PostgreSQL: localhost:5432 (dev/dev/devdb)
- Redis: localhost:6379
- Adminer: http://localhost:8080
- MailHog: http://localhost:8025
- MinIO Console: http://localhost:9001 (minioadmin/minioadmin)
