> 🏠 [Docker Wiki home](https://github.com/reportportal/reportportal/wiki) · ☸️ Kubernetes/Helm users: see the [ReportPortal Kubernetes Wiki](https://github.com/reportportal/kubernetes/wiki)

> ☝️ Before starting, ensure to create a [backup of ReportPortal](https://reportportal.io/docs/installation-steps-advanced/BackupRestoreGuide/) (PostgreSQL database and binary storage) and make sure you can restore it.
>
> ☝️ Migration to 24.x is supported from ReportPortal **v5.7+**.

**Contents**
- [Migration to 24.1](#migration-to-241)
- [Migration to 24.2](#migration-to-242)

# Migration to 24.1

### Notable changes

- Docker Compose file format updated to **3.8**. Check compatibility between Docker Compose and Docker Engine in the [Docker documentation](https://docs.docker.com/compose/compose-file/compose-versioning/).
- ReportPortal uses Docker Compose [anchors](https://docs.docker.com/compose/compose-file/10-fragments/) for reusable values.
- **MinIO replaced by filesystem storage** and **ElasticSearch replaced by OpenSearch**.

> ElasticSearch to OpenSearch data migration isn't required.

> ⚠️ The 24.1 and 24.2 `docker-compose.yml` files use `bitnami/rabbitmq` images that are no longer on Docker Hub. Replace `bitnami/` with `bitnamilegacy/` and keep the same tag, for example `bitnamilegacy/rabbitmq:3.12.2-debian-11-r8`.

## 1. Point the 24.1 `docker-compose.yml` to your existing data

The 24.1 file stores data in the named volumes `storage` and `postgres`. The files ReportPortal wrote through MinIO are read directly from the new storage path; no copy or conversion is needed. You only have to mount the place where your data is now:

| Upgrading from (default setup) | Your data is in | Action |
| --- | --- | --- |
| 5.7.x, 23.1.x (Linux/macOS) | Folders `./data/storage` and `./data/postgres` | Replace the named volumes with these folders (below) |
| 5.7.x, 23.1.x, 23.2 (Windows) | Named volumes `minio` and `postgres` | Replace `storage` with `minio` (below) and add `minio:` under `volumes:` |
| 23.2 (Linux/macOS) | Named volumes `storage` and `postgres` | Keep the volumes as they are |
| Custom setup | Your own paths or volumes | Mount them the same way |

> ⚠️ If the mounts don't match your existing data, ReportPortal starts normally but **empty**: no launches, no attachments, default users. Named volumes are prefixed with the Compose project name, so use the same project name as before (for example `-p reportportal`).

**API, UAT, Jobs, Analyzer and Analyzer Train:**

```yaml
volumes:
  # - storage:/data/storage       # 24.1 default
  - ./data/storage:/data/storage  # or minio:/data/storage on Windows
```

**PostgreSQL:**

```yaml
volumes:
  # - postgres:/var/lib/postgresql/data       # 24.1 default
  - ./data/postgres:/var/lib/postgresql/data  # Windows: keep postgres:/var/lib/postgresql/data
```

## 2. Upgrade ReportPortal

Remove orphan containers (MinIO, Elasticsearch) during the upgrade with `--remove-orphans`, and use your existing project name:

```bash
docker compose -p reportportal up -d --force-recreate --remove-orphans
```

Analyzer models trained before 24.1 aren't carried over. The analyzer trains new models from your data over time.

# Migration to 24.2

Review the changes in `docker-compose.yml` by comparing release tags:
🔗 [Compare 24.1...24.2](https://github.com/reportportal/reportportal/compare/24.1...24.2)

### Notable changes

- **Double-entry environments removed** as of 24.2.0. Remove any double-entry configuration before upgrading.
- Service API has new [AMQP settings](https://github.com/reportportal/reportportal/blob/24.2/docker-compose.yml#L215-L217).
- RabbitMQ needs additional [plugins](https://github.com/reportportal/reportportal/blob/24.2/docker-compose.yml#L101).
- All ReportPortal services use new image versions. Check the latest on [Docker Hub](https://hub.docker.com/u/reportportal).

## 1. Update `docker-compose.yml`

Update your own `docker-compose.yml` with the new environment variables and image versions.

If you run your own RabbitMQ, upgrade your instance or Helm chart to **v3.12+** (required for the shovel plugin) and install:

- [rabbitmq_shovel](https://www.rabbitmq.com/shovel.html)
- [rabbitmq_shovel_management](https://www.rabbitmq.com/docs/shovel#status)
- [rabbitmq_consistent_hash_exchange](https://github.com/rabbitmq/rabbitmq-server/blob/main/deps/rabbitmq_consistent_hash_exchange/README.md)

## 2. Upgrade ReportPortal

```bash
docker compose -p reportportal up -d --force-recreate
```

## PostgreSQL note

24.2 uses PostgreSQL 12; upgrading PostgreSQL is **not required** for 24.2.

> ⚠️ The **24.2.2 and 24.2.3** `docker-compose.yml` files switch to PostgreSQL 16 (`bitnami/postgresql:16.6.0`, now `bitnamilegacy/postgresql:16.6.0`), which can't use the PostgreSQL 12 volume: the `postgres` container keeps restarting with `Permission denied`. Upgrade the database with a dump and restore as in [Migration v25 → PostgreSQL 12](https://github.com/reportportal/reportportal/wiki/Migration-v25#postgresql-12), using the 24.2.2 or 24.2.3 `docker-compose.yml` instead of the 25.1 one.

---

➡️ Next: [Migration v25](https://github.com/reportportal/reportportal/wiki/Migration-v25)
