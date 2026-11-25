> 🏠 [Docker Wiki home](https://github.com/reportportal/reportportal/wiki) · ☸️ Kubernetes/Helm version of this guide: [Migration-v25 in the Kubernetes Wiki](https://github.com/reportportal/kubernetes/wiki/Migration-v25)

[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/reportportal-io)](https://artifacthub.io/packages/search?repo=reportportal-io)
[![Join Slack chat!](https://img.shields.io/badge/slack-join-brightgreen.svg)](https://slack.epmrpp.reportportal.io/)
[![stackoverflow](https://img.shields.io/badge/reportportal-stackoverflow-orange.svg?style=flat)](http://stackoverflow.com/questions/tagged/reportportal)
[![GitHub contributors](https://img.shields.io/badge/contributors-102-blue.svg)](https://reportportal.io/community)
[![Docker Pulls](https://img.shields.io/docker/pulls/reportportal/service-api.svg?maxAge=25920)](https://hub.docker.com/u/reportportal/)
[![License](https://img.shields.io/badge/license-Apache-brightgreen.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Build with Love](https://img.shields.io/badge/build%20with-❤%EF%B8%8F%E2%80%8D-lightgrey.svg)](http://reportportal.io?style=flat)

> ☝️ Before starting, ensure to create a [backup of ReportPortal](https://reportportal.io/docs/installation-steps-advanced/BackupRestoreGuide/)

# Migration to 25.1

![Release 25 1](https://github.com/user-attachments/assets/bb330e6a-fc7b-4991-8002-bf82fb1cfc41)

This guide walks you through upgrading to **ReportPortal 25.1**.
Make sure to review the changes in `docker-compose.yml` by comparing the versions:
🔗 [Compare 24.2...25.1](https://github.com/reportportal/reportportal/compare/24.2...25.1)

## PostgreSQL 16
✅ If you're already using PostgreSQL 16, no additional database migration steps are required.
1. **Download the 25.1 `docker-compose.yml`:**

   ```bash
   curl -LO https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/25.1/docker-compose.yml
   ```

2. **Upgrade ReportPortal:**

   ```bash
   docker compose -p reportportal up -d --force-recreate
   ```

## PostgreSQL 12

🔁 You’ll need to migrate your database manually to work with PostgreSQL 16, which is required in version 25.1.

1. **Backup your current PostgreSQL 12 database:**

   ```bash
   docker exec -t postgres pg_dump -U rpuser -d reportportal > reportportal_24_2_pg12_dump.sql
   ```

2. **Stop and remove all containers:**

   ```bash
   docker compose -p reportportal down
   ```

3. **Remove the old PostgreSQL volume:**

   ```bash
   docker volume rm reportportal_postgres
   ```

4. **Download the 25.1 `docker-compose.yml`:**

   ```bash
   curl -LO https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/25.1/docker-compose.yml
   ```

5. **Start only the new PostgreSQL 16 container:**

   ```bash
   docker compose -p reportportal up -d postgres
   ```

6. **Restore the database from the backup:**

   ```bash
   docker exec -i -e PGPASSWORD=rppass postgres psql -U rpuser -d reportportal < reportportal_24_2_pg12_dump.sql > upgrade_db.log 2>&1
   ```

7. **Start the full ReportPortal stack:**

   ```bash
   docker compose -p reportportal up -d
   ```

---

# Migration to 25.2

<img alt="image" src="https://github.com/user-attachments/assets/1c2be751-515b-46f0-9297-9620a34dc3e9" />


### Notable Changes

- **HTTPS/TLS Support**: Gateway now exposes port 443 with websecure entrypoint and TLS configuration options
- **Analyzer service simplified**: The separate `analyzer-train` service has been removed; training is now handled by the main analyzer
- **Analyzer volume path**: Changed from `/backend/storage` to `/data/storage` for consistency
- **Enhanced healthchecks**: Improved healthcheck configurations across all services
- **Extended analyzer storage options**: New environment variables for MinIO and S3 storage configuration

## PostgreSQL 17

🔁 Version 25.2 upgrades PostgreSQL from 16 to 17. You'll need to migrate your database manually.

1. **Backup your current PostgreSQL 16 database:**

   ```bash
   docker exec -t postgres pg_dump -U rpuser -d reportportal > reportportal_25_1_pg16_dump.sql
   ```

2. **Stop and remove all containers:**

   ```bash
   docker compose -p reportportal down
   ```

3. **Remove the old PostgreSQL volume:**

   ```bash
   docker volume rm reportportal_postgres
   ```

4. **Download the 25.2 `docker-compose.yml`:**

   ```bash
   curl -LO https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/25.2/docker-compose.yml
   ```

5. **Start only the new PostgreSQL 17 container:**

   ```bash
   docker compose -p reportportal up -d postgres
   ```

6. **Restore the database from the backup:**

   ```bash
   docker exec -i -e PGPASSWORD=rppass postgres psql -U rpuser -d reportportal < reportportal_25_1_pg16_dump.sql > upgrade_db.log 2>&1
   ```

7. **Start the full ReportPortal stack:**

   ```bash
   docker compose -p reportportal up -d
   ```

## RabbitMQ 4.x

⚠️ RabbitMQ has been upgraded from 3.13 to 4.1. This is a major version upgrade.

For most deployments, the upgrade is seamless. However, if you have custom RabbitMQ configurations, review the [RabbitMQ 4.0 Release Notes](https://www.rabbitmq.com/release-information) for any breaking changes.

If you experience issues after upgrade:

1. **Stop all containers:**

   ```bash
   docker compose -p reportportal down
   ```

2. **Remove RabbitMQ volume (if needed):**

   ```bash
   docker volume rm reportportal_reportportal_rabbitmq_1
   ```

3. **Restart the stack:**

   ```bash
   docker compose -p reportportal up -d
   ```

## Analyzer Storage Migration

The analyzer service volume mount has changed from `/backend/storage` to `/data/storage`. If you're using local filesystem storage, the analyzer data will be stored in a new location.

> 💡 **No manual migration required**: You don't need to migrate analyzer storage data manually. The analyzer will automatically retrain ML models based on your existing data in ReportPortal. Simply start the new stack and the models will be rebuilt over time as the analyzer processes your test results. This may take some time depending on the amount of historical data.

For existing analyzer data migration (optional, to speed up model availability):

```bash
# After starting the new stack, copy existing analyzer data if needed
docker exec -it <analyzer_container> cp -r /backend/storage/* /data/storage/analyzer/ 2>/dev/null || true
```

## Quick Upgrade (If PostgreSQL 16 → 17 Migration Not Required)

If you need to keep PostgreSQL 16 for compatibility reasons, you can override the image:

```bash
# Download 25.2 compose file
curl -LO https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/25.2/docker-compose.yml

# Set environment variable to use PostgreSQL 16
export POSTGRES_IMAGE=bitnami/postgresql:16.6.0

# Start with custom postgres image
docker compose -p reportportal up -d
```

> ⚠️ **Note**: Using PostgreSQL 16 with 25.2 is not officially supported and may cause issues. It's recommended to complete the full migration to PostgreSQL 17.

---

➡️ Next: [Migration v26](https://github.com/reportportal/reportportal/wiki/Migration-v26)
