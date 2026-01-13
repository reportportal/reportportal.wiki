 [Archived] Migration to ReportPortal v23.x

> **Status:** Archived  
> This guide applies to migrations from **ReportPortal v5.x → v23.x** (including **v23.1**, **v23.1.1** and **23.2**).  
> It is provided for historical reference only.

---

## Supported Migration Paths

- **From:** ReportPortal v5.x (e.g. 5.7.5)  
- **To:** ReportPortal v23.x (23.1, 23.1.1)

---

## Prerequisites

Before starting the migration:

- Back up your **PostgreSQL database**
- Back up your **binary storage** (local filesystem, MinIO, or Amazon S3)
- Ensure you can restore your environment if needed

---

## Migration Using Docker

### 1. Download the Docker Compose file

```bash
curl -LO https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/23.1.1/docker-compose.yml
```

> `23.1.1` is the recommended patch release within the v23.x line.

---

### 2. Adjust environment variables

Review and update the environment variables in `docker-compose.yml`, especially:

- Database credentials  
- Storage configuration

---

### 3. Upgrade ReportPortal

```bash
docker compose -p reportportal up -d --force-recreate
```

---

### 4. Post-migration steps

- If `doubleEntry.enable=true` was used in v5.x, **ElasticSearch index regeneration is required**
- If migrating binary storage, follow the relevant storage migration steps

---

## Migration Using Kubernetes (Helm)

### 1. Back up storage and database

Ensure backups exist for:

- PostgreSQL  
- Binary storage (MinIO or Amazon S3)

---

### 2. Add the ReportPortal Helm repository

```bash
helm repo add reportportal https://reportportal.github.io/kubernetes
helm repo update
```

---

### 3. Storage configuration changes (v23.1.1+)

Starting with **v23.1.1**, the storage configuration was refactored:

- The `minio` block was replaced by the `storage` block
- ReportPortal uses **JCloud** for binary storage
- Supported storage types:
  - `minio`
  - `s3`

#### Example: MinIO configuration change

**Before v23.1.1**

```yaml
minio:
  enabled: true
  type: minio
  endpoint: http://minio:9000
```

**After v23.1.1**

```yaml
storage:
  type: minio
  endpoint: http://minio:9000
  bucket:
    type: multi
    bucketDefaultName: rp-bucket
```

If you were already using MinIO, this is a **configuration refactor**, not a data migration.

---

### 4. Upgrade the Helm release

```bash
helm upgrade my-release \
  -f values.yaml \
  reportportal/reportportal \
  --wait
```

---

### 5. Optional: Migrate from MinIO to Amazon S3

If switching from MinIO to Amazon S3:

- Follow the dedicated storage migration guides
- Ensure your bucket structure matches the configured `storage.bucket.type`

---

### 6. ElasticSearch reindexing (conditional)

If `doubleEntry.enable=true` is enabled:

- Regenerate ElasticSearch indexes after the upgrade

---

## Known Breaking Changes in v23.x

- Storage configuration refactor (`minio` → `storage`)
- Introduction of JCloud storage abstraction
- ElasticSearch reindex required when using double-entry mode

---

## Notes

- This migration guide is **archived** and no longer actively maintained  
- For newer versions, refer to the latest ReportPortal migration documentation

Additional Notes for v23.2

* OpenSearch support was introduced as a preview

* ElasticSearch remains the default and recommended option

* To use OpenSearch:

* Configure OS_HOST, OS_PORT, OS_PROTOCOL

* Still populate ElasticSearch-related values where required

* Full OpenSearch support is completed in later versions