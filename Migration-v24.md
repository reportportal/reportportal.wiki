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

> ⚠️ **Changing the volume paths in steps 1 and 2 is optional.** The released [24.1](https://github.com/reportportal/reportportal/blob/24.1/docker-compose.yml) and [24.2](https://github.com/reportportal/reportportal/blob/24.2/docker-compose.yml) `docker-compose.yml` files use the named volumes `storage` and `postgres`. If you change the paths, stop ReportPortal and copy the existing data to the new paths first. Otherwise the services start with empty storage and an **empty database**.

## 1. Update storage volume paths

Apply this change to the **API, UAT, Jobs, Analyzer and Analyzer Train** services in `docker-compose.yml`.

Before 24.1:

```yaml
volumes:
  - storage:/data/storage
```

From 24.1:

```yaml
volumes:
  - ./local_path_to_your_storage:/data/storage
```

## 2. Update the PostgreSQL volume path

Before 24.1:

```yaml
volumes:
  - postgres:/var/lib/postgresql/data
```

From 24.1:

```yaml
volumes:
  - ./local_path_to_your_postgres_data:/var/lib/postgresql/data
```

## 3. Upgrade ReportPortal

Remove orphan containers during the upgrade with `--remove-orphans`:

```bash
docker compose up -d --force-recreate --remove-orphans
```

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

PostgreSQL 16 was introduced after 24.2 (in the `master` branch); upgrading PostgreSQL 12 → 16 is **not required** for 24.2.
When you do upgrade, follow [Upgrading PostgreSQL for ReportPortal](https://github.com/reportportal/reportportal/wiki/Upgrading-PostgreSQL-for-ReportPortal).

---

➡️ Next: [Migration v25](https://github.com/reportportal/reportportal/wiki/Migration-v25)
