# 🐳 Docker Compose Templates

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)](https://docs.docker.com/compose/)
[![Templates](https://img.shields.io/badge/Templates-6-28a745)](./templates/)

**Production-ready Docker Compose templates for common development and deployment stacks.** Every template includes health checks, resource limits, secrets management, custom networks, and named volumes — ready to `docker compose up` in seconds.

---

## Why These Templates?

Setting up local development environments or staging stacks involves repeating the same patterns: health checks, restart policies, resource limits, volume management, and secret handling. These templates encode **production-grade patterns** so you start right:

```mermaid
graph LR
    subgraph "Without Templates"
        A["docker-compose.yml"] --> B["No Health Checks"]
        B --> C["No Resource Limits"]
        C --> D["Secrets in ENV vars"]
        D --> E["No Network Isolation"]
    end

    subgraph "With Templates"
        F["cp template .<br/>docker compose up"] --> G["Health Checks ✅<br/>Resource Limits ✅<br/>Docker Secrets ✅<br/>Network Isolation ✅<br/>Named Volumes ✅"]
    end

    style F fill:#2496ED,color:#fff
    style G fill:#28a745,color:#fff
```

---

## 📦 Templates

| Template | Description | Services | Ports |
|----------|-------------|----------|-------|
| [web-fullstack](#web-fullstack) | Full-stack web app | Nginx + App + PostgreSQL + Redis | 80, 443 |
| [microservices](#microservices) | Microservices architecture | Traefik + Services + PostgreSQL + Redis + Jaeger | 80, 443, 8080, 16686 |
| [monitoring](#monitoring) | Observability stack | Prometheus + Grafana + Loki + AlertManager + Promtail | 3000, 9090, 9093, 3100 |
| [data-pipeline](#data-pipeline) | Stream processing | Kafka (KRaft) + Schema Registry + ksqlDB + Connect + UI | 9092, 8081, 8088, 8083, 8080 |
| [elk-stack](#elk-stack) | Log management | Elasticsearch + Logstash + Kibana + Filebeat | 9200, 5601, 5044 |
| [development](#development) | Developer toolkit | PostgreSQL + Redis + MailHog + MinIO + Adminer | 5432, 6379, 8025, 9001, 8080 |

---

## 🏗️ Architecture Diagrams

### web-fullstack

```mermaid
graph LR
    CLIENT["Client"] --> NGINX["Nginx<br/>:80/:443"]
    NGINX --> APP["App<br/>:3000<br/>x2 replicas"]
    APP --> PG["PostgreSQL<br/>:5432"]
    APP --> REDIS["Redis<br/>:6379"]

    subgraph "Frontend Network"
        NGINX
        APP
    end

    subgraph "Backend Network (internal)"
        PG
        REDIS
    end

    style CLIENT fill:#333,color:#fff
    style NGINX fill:#009639,color:#fff
    style APP fill:#2496ED,color:#fff
    style PG fill:#336791,color:#fff
    style REDIS fill:#DC382D,color:#fff
```

**Features:** Reverse proxy with SSL, 2 app replicas, Docker secrets for DB password, internal backend network, persistent volumes.

---

### microservices

```mermaid
graph TD
    CLIENT["Client"] --> GW["Traefik Gateway<br/>:80/:443"]
    GW -->|"/api/users"| US["User Service<br/>:8001 x2"]
    GW -->|"/api/orders"| OS["Order Service<br/>:8002 x2"]
    US & OS --> PG["PostgreSQL<br/>:5432"]
    US & OS --> REDIS["Redis<br/>:6379"]
    US & OS --> JGR["Jaeger<br/>:16686"]

    subgraph "Frontend"
        GW
    end

    subgraph "Backend (internal)"
        US
        OS
        PG
        REDIS
        JGR
    end

    style GW fill:#1a1a2e,color:#fff
    style US fill:#2496ED,color:#fff
    style OS fill:#2496ED,color:#fff
    style PG fill:#336791,color:#fff
    style REDIS fill:#DC382D,color:#fff
    style JGR fill:#60d399,color:#000
```

**Features:** Traefik routing with labels, Jaeger distributed tracing, per-service replicas, isolated backend network, database-per-service via schemas.

---

### monitoring

```mermaid
graph TB
    APPS["Your Applications"] -->|"metrics"| PROM["Prometheus<br/>:9090"]
    APPS -->|"logs"| PT["Promtail"]
    PT --> LOKI["Loki<br/>:3100"]
    PROM --> GRAF["Grafana<br/>:3000"]
    LOKI --> GRAF
    PROM -->|"alerts"| AM["AlertManager<br/>:9093"]

    style APPS fill:#333,color:#fff
    style PROM fill:#e6522c,color:#fff
    style GRAF fill:#f46800,color:#fff
    style LOKI fill:#f46800,color:#fff
    style PT fill:#f46800,color:#fff
    style AM fill:#e6522c,color:#fff
```

**Features:** 30-day metric retention, Grafana plugins auto-installed, provisioned datasources and dashboards, AlertManager for notifications.

---

### data-pipeline

```mermaid
graph LR
    PROD["Producers"] --> KAFKA["Kafka (KRaft)<br/>:9092"]
    KAFKA --> SR["Schema Registry<br/>:8081"]
    KAFKA --> KSQL["ksqlDB<br/>:8088"]
    KAFKA --> KC["Kafka Connect<br/>:8083"]
    KAFKA --> UI["Kafka UI<br/>:8080"]
    KC --> SINK["External Sinks"]

    style KAFKA fill:#231f20,color:#fff
    style SR fill:#231f20,color:#fff
    style KSQL fill:#231f20,color:#fff
    style KC fill:#231f20,color:#fff
    style UI fill:#231f20,color:#fff
```

**Features:** Kafka KRaft mode (no Zookeeper), Avro schema management, real-time stream processing via ksqlDB, connectors for external systems, web UI for management.

---

### elk-stack

```mermaid
graph LR
    APPS["Applications"] --> FB["Filebeat"]
    FB --> LS["Logstash<br/>:5044"]
    LS --> ES["Elasticsearch<br/>:9200"]
    ES --> KIB["Kibana<br/>:5601"]

    style APPS fill:#333,color:#fff
    style FB fill:#00bfb3,color:#000
    style LS fill:#fec514,color:#000
    style ES fill:#fed10a,color:#000
    style KIB fill:#e8478b,color:#fff
```

**Features:** Filebeat log shipping, Logstash parsing/enrichment, Elasticsearch indexing, Kibana dashboards, xpack security enabled.

---

### development

```mermaid
graph TD
    DEV["Developer"] --> ADM["Adminer<br/>:8080"]
    DEV --> MH["MailHog<br/>:8025"]
    DEV --> MC["MinIO Console<br/>:9001"]

    ADM --> PG["PostgreSQL<br/>:5432"]
    APP["Your App"] --> PG
    APP --> REDIS["Redis<br/>:6379"]
    APP --> MH
    APP --> MINIO["MinIO (S3)<br/>:9000"]

    style DEV fill:#333,color:#fff
    style PG fill:#336791,color:#fff
    style REDIS fill:#DC382D,color:#fff
    style MH fill:#0e9c47,color:#fff
    style MINIO fill:#c72e49,color:#fff
    style ADM fill:#2496ED,color:#fff
```

**Features:** PostgreSQL + Adminer GUI, Redis cache, MailHog for email testing, MinIO for S3-compatible storage, all accessible without cloud accounts.

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/sanjaysundarmurthy/docker-compose-templates.git
cd docker-compose-templates

# Start any template
cd templates/web-fullstack
cp .env.example .env              # Configure environment
mkdir -p secrets                  # Create secrets directory
echo "strongpassword" > secrets/db_password.txt
docker compose up -d

# Check health
docker compose ps
docker compose logs -f
```

---

## ✅ Standards Applied

Every template enforces these production patterns:

```mermaid
graph TD
    T["Template"] --> HC["🏥 Health Checks<br/>All services monitored"]
    T --> RL["📊 Resource Limits<br/>CPU + Memory bounded"]
    T --> SEC["🔒 Secrets<br/>Docker secrets, not ENV"]
    T --> NV["📁 Named Volumes<br/>Persistent data"]
    T --> CN["🌐 Custom Networks<br/>Service isolation"]
    T --> RP["🛑 Restart Policies<br/>unless-stopped"]
    T --> EF["📝 .env.example<br/>Documented variables"]

    style T fill:#2496ED,color:#fff
```

| Standard | Implementation |
|----------|---------------|
| Health checks | Every service has `healthcheck` with test, interval, timeout, retries |
| Resource limits | CPU and memory limits via `deploy.resources` |
| Secrets | Sensitive values via `secrets:` (file-based), not environment variables |
| Named volumes | All persistent data uses named volumes with local driver |
| Custom networks | Frontend/backend separation, internal networks for databases |
| Restart policies | `restart: unless-stopped` on all services |
| Dependency ordering | `depends_on` with `condition: service_healthy` |

---

## 📋 Template Details

### Requirements

| Prerequisite | Minimum Version |
|-------------|----------------|
| Docker Engine | 24.0+ |
| Docker Compose | v2.20+ (built into Docker Desktop) |

### Environment Files

Each template includes a `.env.example` — copy it to `.env` before starting:

| Template | `.env.example` | Secrets Directory |
|----------|:--------------:|:-----------------:|
| web-fullstack | ✅ | `secrets/db_password.txt` |
| microservices | ✅ | `secrets/db_password.txt` |
| monitoring | ✅ | `secrets/grafana_password.txt` |
| data-pipeline | ✅ | — |
| elk-stack | ✅ | — |
| development | ✅ | — |

---

## 🔧 Customization

### Adding a Service

```yaml
# Add to any template's docker-compose.yml
services:
  my-service:
    image: my-image:1.0
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:8080/health"]
      interval: 15s
      timeout: 5s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M
    networks:
      - backend
```

### Scaling Services

```bash
# Scale a specific service
docker compose up -d --scale user-service=4

# Scale in docker-compose.yml
services:
  app:
    deploy:
      replicas: 3
```

---

## 🤝 Contributing

1. Fork the repository
2. Create your template in `templates/your-template/`
3. Include `docker-compose.yml`, `README.md`, and `.env.example`
4. Follow the standards (health checks, resource limits, secrets, networks)
5. Open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 🔗 Related Projects

Part of the **DevOps Principal Mastery** toolkit:

| Project | Description |
|---------|-------------|
| [devops-cli](https://github.com/sanjaysundarmurthy/devops-cli) | DevOps Swiss Army Knife CLI tool |
| [terraform-modules](https://github.com/sanjaysundarmurthy/terraform-modules) | Production-ready Azure Terraform module library |
| [helm-charts](https://github.com/sanjaysundarmurthy/helm-charts) | Production-ready Kubernetes Helm charts |
