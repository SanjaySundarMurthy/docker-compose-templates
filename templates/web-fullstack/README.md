# Web Fullstack Template

Full-stack web application with reverse proxy, app server, database, and cache.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| nginx | nginx:1.25-alpine | 80, 443 | Reverse proxy + SSL termination |
| app | Custom build | 3000 (internal) | Application server |
| postgres | postgres:16-alpine | 5432 (internal) | Primary database |
| redis | redis:7-alpine | 6379 (internal) | Cache + session store |

## Quick Start

```bash
cp .env.example .env
mkdir -p secrets && echo "your-password" > secrets/db_password.txt
docker compose up -d
```

## Architecture

```
Internet → Nginx (80/443) → App (3000) → PostgreSQL (5432)
                                       → Redis (6379)
```

- **frontend** network: nginx ↔ app
- **backend** network: app ↔ postgres, redis (internal, no external access)
