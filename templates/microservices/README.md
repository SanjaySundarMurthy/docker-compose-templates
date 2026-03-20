# Microservices Template

Microservices architecture with API gateway, service discovery, and distributed tracing.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| gateway | traefik:v3.0 | 80, 443, 8080 | API gateway + load balancer |
| user-service | Custom | 8001 (internal) | User management API |
| order-service | Custom | 8002 (internal) | Order management API |
| postgres | postgres:16-alpine | 5432 (internal) | Shared database |
| redis | redis:7-alpine | 6379 (internal) | Distributed cache |
| jaeger | jaegertracing/all-in-one:1.54 | 16686 | Distributed tracing UI |

## Architecture

```
Internet → Traefik (80/443) ──→ user-service (8001) → Postgres
                              ├→ order-service (8002) → Postgres
                              │                       → Redis
                              └→ Jaeger UI (16686)
```
