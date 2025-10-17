# Stock Terminal Infrastructure

This document outlines how to manage the Docker-based infrastructure for the Stock Terminal application.

## 🚀 Getting Started

All commands use `docker compose` with the `infra/docker-compose.yml` file and `infra/.env` for environment variables.

### Start All Services

To start all services in detached mode:
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d
```
Check the status of all running services:
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env ps
```

### Start Web Gateway (if applicable)

If `web-gateway/` contains a Dockerfile and a minimal Spring Boot app:
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d --build web-gateway
docker compose -f infra/docker-compose.yml --env-file infra/.env logs -f web-gateway
```

### Stop Services

To stop all services without deleting their volumes (data):
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env down
```
To stop all services and wipe all data (delete volumes):
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env down -v
```

## 🔍 Monitoring and Logs

### Tail Logs for a Specific Service

Replace `<service>` with one of the following: `minio`, `minio-init`, `zookeeper`, `kafka`, `schema-registry`, `clickhouse`, `prometheus`, `grafana`, `kafka-init`, `web-gateway`.
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env logs -f <service>
```

## ✅ Sanity Checks & Quick URLs

Here's a list of endpoints to verify the services and their respective URLs:

| Service           | URL                                     | Expected Output / Login Details                               |
| :---------------- | :-------------------------------------- | :------------------------------------------------------------ |
| **Web Gateway**   | `http://localhost:8080/health`          | (If running)                                                  |
|                   | `http://localhost:8080/actuator/health` | (If running)                                                  |
| **MinIO Console** | `http://localhost:9001`                 | Login with `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` from `infra/.env` |
| **ClickHouse**    | `http://localhost:8123/ping`            | `Ok.`                                                         |
|                   | `http://localhost:8123/?query=SELECT+version()` | Returns ClickHouse version                                    |
| **Schema Registry** | `http://localhost:8081/subjects`        | `[]` (empty array if no subjects registered yet)              |
| **Prometheus**    | `http://localhost:9090/targets`         | (Browser) Shows configured targets                            |
| **Grafana**       | `http://localhost:3000`                 | Login: `admin` / `admin`                                      |
| **Kafka Broker**  | `localhost:29092`                       | (Host broker address)                                         |

## 🛠️ Advanced Operations

### Start Infrastructure Only (No Application)

This command starts core infrastructure services without the `web-gateway`.
```bash
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d minio minio-init zookeeper kafka schema-registry clickhouse prometheus grafana kafka-init
```

# Stop everything (keep data)
docker compose -f infra/docker-compose.yml --env-file infra/.env down

# Stop everything (wipe data)
docker compose -f infra/docker-compose.yml --env-file infra/.env down -v


# From repo root
## 0) Clean slate (wipes volumes/data)
docker compose -f infra/docker-compose.yml --env-file infra/.env down -v

## 1) Start MinIO + init (bucket + app user)
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d minio
docker compose -f infra/docker-compose.yml --env-file infra/.env up minio-init

## 2) Start core infra
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d \
  zookeeper kafka schema-registry clickhouse prometheus grafana kafka-init

## 3) (Optional) Start the app
docker compose -f infra/docker-compose.yml --env-file infra/.env up -d --build web-gateway

## 4) Check status
docker compose -f infra/docker-compose.yml --env-file infra/.env ps

## 5) Tail logs for any service
docker compose -f infra/docker-compose.yml --env-file infra/.env logs -f <service>

## 6) Sanity checks
curl 'http://localhost:8123/ping'                 # ClickHouse -> Ok
curl 'http://localhost:8081/subjects'             # Schema Registry -> []
# Open in browser:
# MinIO Console:   http://localhost:9001  (root creds from .env)
# Prometheus:      http://localhost:9090/targets
# Grafana:         http://localhost:3000  (admin/admin)
# Web Gateway:     http://localhost:8080/health
## 7) Stop (keep data)
docker compose -f infra/docker-compose.yml --env-file infra/.env down