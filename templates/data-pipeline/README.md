# Data Pipeline Template

Event streaming platform with Kafka, Schema Registry, stream processing, and connectors.

## Services

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| kafka | confluentinc/cp-kafka:7.6.0 | 9092 | Message broker (KRaft mode) |
| schema-registry | confluentinc/cp-schema-registry:7.6.0 | 8081 | Schema management |
| ksqldb-server | confluentinc/cp-ksqldb-server:7.6.0 | 8088 | Stream processing |
| kafka-connect | confluentinc/cp-kafka-connect:7.6.0 | 8083 | Source/sink connectors |
| kafka-ui | provectuslabs/kafka-ui:v0.7.1 | 8080 | Management UI |

## Quick Start

```bash
docker compose up -d
```

- Kafka UI: http://localhost:8080
- Schema Registry: http://localhost:8081
- ksqlDB: http://localhost:8088
- Kafka Connect: http://localhost:8083
