> **Status:** Archived  
> This guide applies to migrations from **ReportPortal v5.7+ → v24.x** (including **v24.1** and **v24.2**).  
> It is provided for historical reference only.

---

## Supported Migration Paths

- **From:** ReportPortal v5.7 and later  
- **To:** ReportPortal v24.x (24.1, 24.2)

---

## Prerequisites

Before starting the migration:

- Back up your **PostgreSQL database**
- Back up your **binary storage**
- Ensure you can restore your environment if needed

> Kubernetes-specific instructions were moved to the ReportPortal Kubernetes Wiki starting with v24.x.

---

## Major Changes Introduced in v24.x

- Docker Compose updated to **version 3.8**
- **MinIO replaced by filesystem-based storage**
- **ElasticSearch replaced by OpenSearch**
- Introduction of reusable values via **Docker Compose anchors**
- Removal of **double-entry environments** (starting v24.2)

> Migration from ElasticSearch to OpenSearch **is not required** for v24.1.

---

## Migration Using Docker

### 1. Update volume configuration (v24.1)

Starting with v24.1, ReportPortal uses filesystem-based storage instead of MinIO.

#### Update storage volume paths

**Before v24.1**

```yaml
volumes:
  - storage:/data/storage
```

**After v24.1**

```yaml
volumes:
  - ./local_path_to_your_storage:/data/storage
```

Apply this change to the following services:

- API
- UAT
- Jobs
- Analyzer
- Analyzer Train

---

### 2. Update PostgreSQL volume path

**Before v24.1**

```yaml
volumes:
  - postgres:/var/lib/postgresql/data
```

**After v24.1**

```yaml
volumes:
  - ./local_path_to_your_postgres_data:/var/lib/postgresql/data
```

---

### 3. Upgrade ReportPortal (v24.1)

To ensure a clean upgrade, remove orphan containers:

```bash
docker compose up -d --force-recreate --remove-orphans
```

---

## Additional Changes in v24.2

### 1. Double-entry environments removed

- Double-entry environments were fully removed starting from **v24.2.0**
- Any existing double-entry configuration must be removed before upgrade

---

### 2. RabbitMQ requirements updated

ReportPortal v24.2 introduces new AMQP-related settings and requires additional RabbitMQ plugins.

If you use your own RabbitMQ instance:

- Upgrade RabbitMQ to **v3.12+**
- Ensure the following plugins are installed:

  - `rabbitmq_shovel`
  - `rabbitmq_shovel_management`
  - `rabbitmq_consistent_hash_exchange`

If using Helm, upgrade your RabbitMQ chart accordingly.

---

### 3. Service image updates

- All ReportPortal services use **new image versions**
- Verify and update image tags from Docker Hub as needed

---

### 4. Upgrade ReportPortal (v24.2)

```bash
docker compose -p reportportal up -d --force-recreate
```

---

## PostgreSQL Version Notes

- PostgreSQL **v16** was introduced in the master branch after v24.2
- Migration from PostgreSQL v12 to v16 is **not required** for v24.2
- Refer to the official PostgreSQL upgrade documentation before upgrading

---

## Notes

- This migration guide is **archived** and no longer actively maintained  
- For newer versions, refer to the latest ReportPortal migration documentation
