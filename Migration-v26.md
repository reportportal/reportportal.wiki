> 🏠 [Docker Wiki home](https://github.com/reportportal/reportportal/wiki) · ☸️ Kubernetes/Helm version of this guide: [Migration-v26 in the Kubernetes Wiki](https://github.com/reportportal/kubernetes/wiki/Migration-v26)

# Migration to 26.0.5

<img alt="Component Update 26 0 5" src="https://github.com/user-attachments/assets/a6ca3552-ed26-4bb2-a19a-874197ebd6f6" />

## ⚠️ Breaking Changes

- **PostgreSQL:** Switched to official `postgres:18.4` image. Direct volume re-use from older/Bitnami versions is **not supported** due to major PostgreSQL version and data directory layout changes.
- **RabbitMQ:** Switched to `rabbitmq:4.3.4-management` with required configuration mounts (`deprecated_features.permit.queue_master_locator = true`).
- **OpenSearch:** Upgraded to `opensearchproject/opensearch:3.8.0`.

## Overview

The key change in this release is updating core infrastructure components to official upstream images and major versions. 

⚠️ **A major database upgrade requires a dump and restore.** The PostgreSQL data directory structure from older releases is incompatible with PostgreSQL 18.x. 

⚠️ **DOWNTIME IS REQUIRED.** This migration requires stopping services, recreating volumes for PostgreSQL and OpenSearch, and restoring database state from a backup.

| Component | Before | After | Data |
|---|---|---|---|
| PostgreSQL | Bitnami / Older Postgres | `postgres:18.4` | **Requires migration (dump/restore)** |
| RabbitMQ | Legacy RabbitMQ | `rabbitmq:4.3.4-management` | No backup needed — queues are ephemeral |
| OpenSearch | `opensearchproject/opensearch:2.x` | `opensearchproject/opensearch:3.8.0` | Fresh volume — requires re-indexing via UI |
| Core Services | `26.x.x` | `26.0.5` | Handled by `migrations` container |

---

## Migration Steps

### 0. Pre-checks & Backup

**1. RabbitMQ:** Confirm all reporting queues are empty (no in-flight events).

```bash
docker compose exec rabbitmq rabbitmqctl list_queues name messages

```

**2. PostgreSQL:** Create an SQL dump of the existing database before stopping the environment.

```bash
docker compose exec -T postgres pg_dump -U ${POSTGRES_USER:-rpuser} ${POSTGRES_DB:-reportportal} > reportportal_backup_$(date +%F).sql

```

---

### 1. Stop Current Stack

Stop and remove running containers:

```bash
docker compose down

```

---

### 2. Delete Deprecated Named Volumes

Delete the old PostgreSQL and OpenSearch persistent volumes so fresh containers can initialize clean data directories:

```bash
# List volumes to verify exact names (usually <project_name>_<volume_name>)
docker volume ls | grep reportportal

# Delete PostgreSQL and OpenSearch volumes
docker volume rm <project_name>_postgres
docker volume rm <project_name>_opensearch

```

---

### 3. Update `docker-compose.yml`

Update your `docker-compose.yml` file with the 26.0.5 service definitions:

1. **PostgreSQL:** Image `postgres:18.4`
2. **RabbitMQ:** Image `rabbitmq:4.3.4-management` + `configs` section (`rabbitmq_extra_config` & `rabbitmq_enabled_plugins`)
3. **OpenSearch:** Image `opensearchproject/opensearch:3.8.0`
4. **Core Services:** Update images to `5.15.x` versions (`migrations:5.15.4`, `api:5.15.4`, `ui:5.15.5`, `jobs:5.15.2`, `uat:5.15.1`, `service-auto-analyzer:5.15.5`).

---

### 4. Initialize PostgreSQL & Restore Dump

Start **only** the PostgreSQL service first to allow it to initialize a clean database structure without `migrations` or `api` running concurrently (preventing Liquibase race conditions).

#### Step 4.1: Start PostgreSQL

```bash
docker compose up -d postgres

```

Wait until PostgreSQL is healthy:

```bash
docker compose ps postgres

```

#### Step 4.2: Restore SQL Dump

Restore your backup into the freshly initialized container:

```bash
docker compose exec -T postgres psql -U ${POSTGRES_USER:-rpuser} -d${POSTGRES_DB:-reportportal} < reportportal_backup_<date>.sql

```

Verify that tables were successfully restored:

```bash
docker compose exec -it postgres psql -U ${POSTGRES_USER:-rpuser} -d${POSTGRES_DB:-reportportal} -c "\dt"

```

---

### 5. Start Full ReportPortal Stack

Now start all remaining services. The `migrations` container will run automatically, detect the existing schema, and apply only the delta migrations to `26.0.5`.

```bash
docker compose up -d

```

---

### 6. Post-Upgrade Verification & Required Steps

1. **Check Service Health & Logs:**
```bash
docker compose ps
docker compose logs -f api

```


2. **Verify RabbitMQ Plugins:**
```bash
docker compose exec rabbitmq rabbitmq-plugins list -e

```

3. **⚠️ Re-index OpenSearch via ReportPortal UI:**
Because OpenSearch was recreated with fresh volumes, the search indices must be regenerated:
* Log into ReportPortal UI as a **Superadmin**.
* Navigate to **Project Settings** → **Analyzer**.
* Click **Generate Index** (or **Reindex All**) to populate OpenSearch with log data from PostgreSQL.

---

➡️ Next: [Migration v26.1 (26.0 → 26.1)](https://github.com/reportportal/reportportal/wiki/Migration-v26.1)
