> **Status:** Archived  
> This guide applies to migrations from **ReportPortal v4.3+ → v5.x** (including **v5.0 – v5.7.4**).  
> It is provided for historical reference only.

---

## Supported Migration Paths

- **From:** ReportPortal v4.3 and later  
- **To:** ReportPortal v5.x

---

## Overview of Major Changes in v5

ReportPortal v5 introduced significant architectural changes compared to v4:

- **Consul removed**
- **MongoDB replaced with PostgreSQL 12**
- **RabbitMQ introduced** for:
  - Client → API communication
  - Internal service communication
- **Binary storage decoupled from database**
  - MinIO (default and recommended)
  - Local filesystem (optional)
- **Kubernetes support introduced**

These changes make v5 the largest breaking upgrade in ReportPortal history.

---

## Prerequisites

Before starting:

- Back up **MongoDB**, **PostgreSQL**, and **binary storage**
- Ensure at least **8 GB RAM** for migration services
- Avoid using ReportPortal during migration

---

## Deployment Options

You can either:

1. Perform a **clean deployment** of v5 (no data migration), or  
2. Perform a **data migration from v4 to v5**

---

## Option 1: Clean Deployment (No Data Migration)

### Binary Storage Configuration

#### MinIO (recommended)

Default docker-compose configuration includes MinIO.  
Change access credentials for security:

```yaml
environment:
  - RP_BINARYSTORE_TYPE=minio
  - RP_BINARYSTORE_MINIO_ENDPOINT=http://minio:9000
  - RP_BINARYSTORE_MINIO_ACCESSKEY=minio
  - RP_BINARYSTORE_MINIO_SECRETKEY=minio123
```

#### Filesystem (optional)

Add volume mounts:

```yaml
volumes:
  - ./data/storage:/data/storage
```

Set environment variables:

```yaml
environment:
  - RP_BINARYSTORE_TYPE=filesystem
  - RP_BINARYSTORE_PATH=/data/storage
```

---

### RabbitMQ Configuration (optional)

If using an external RabbitMQ instance:

```yaml
environment:
  - RP_AMQP_ADDRESSES=amqp://user:pass@host:port
  - RP_AMQP_API-ADDRESSES=http://apiuser:apipass@host:port/api
  - RP_AMQP_QUEUES=10
```

Analyzer service:

```yaml
environment:
  - AMQP_URL=amqp://user:pass@host:port
```

---

### PostgreSQL Configuration (optional)

If using an external PostgreSQL instance:

```yaml
environment:
  - RP_DB_URL=jdbc:postgresql://host:port/db
  - RP_DB_USER=rpuser
  - RP_DB_PASS=rppass
```

---

## Option 2: Data Migration from v4 to v5

> Supported only from **ReportPortal v4.3+**

Migration can take **many hours or days** depending on data size.

### Migration Types

- **Configuration migration**
  - Users, projects, dashboards, widgets, filters
- **Full data migration**
  - Configuration + launches, items, logs, attachments

---

### Step 1: Configuration Migration

Run the `settings-migration` service with:

- MongoDB connection
- PostgreSQL connection
- Binary storage configuration

After completion, ReportPortal v5 is deployed with migrated configuration.

---

### Step 2: Full Data Migration (optional)

Run the `data-migration` service with:

- Increased JVM memory (`-Xmx8g`)
- MongoDB connection
- PostgreSQL connection
- Binary storage configuration
- Date-based filters (`RP_*_KEEPFROM`)

Migration may take **up to 72 hours** for large datasets.

---

## Migration Verification

- Migration services stop automatically when finished
- Verify status using PostgreSQL tables:
  - `batch_job_execution`
  - `batch_step_execution`

---

## Post-Migration Actions

After migration:

- Regenerate **ML Analyzer indexes**
- Update **user access tokens**
- Review installed plugin prototypes (JIRA, Rally)

---

## Incremental Updates Within v5.x

### v5.1 – v5.3

- Password encryption changed → users must reset passwords
- ML Analyzer improvements → regenerate ElasticSearch index

---

### v5.4

- New job handling service
- Data retention logic rewritten
- Long migrations expected for large databases

---

### v5.5 – v5.6

- ML Analyzer improvements
- ElasticSearch index regeneration required

---

### v5.7 – v5.7.3

- Jira Cloud and Azure DevOps plugins added
- RabbitMQ virtual host support introduced

---

### v5.7.4 (Double Entry)

- Double entry enabled by default
- Logs stored in ElasticSearch
- ElasticSearch resource requirements increased

To disable double entry:

- Docker: remove ES-related env variables
- Kubernetes: set `elasticsearch.doubleEntry.enable=false`

ElasticSearch index regeneration required when double entry is enabled.

---

## Notes

- This migration guide is **archived**
- v5.x is end-of-life
- For newer versions, refer to the latest ReportPortal migration documentation
