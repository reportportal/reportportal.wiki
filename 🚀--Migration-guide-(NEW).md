[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/reportportal-io)](https://artifacthub.io/packages/search?repo=reportportal-io)
[![Join Slack chat!](https://img.shields.io/badge/slack-join-brightgreen.svg)](https://slack.epmrpp.reportportal.io/)
[![stackoverflow](https://img.shields.io/badge/reportportal-stackoverflow-orange.svg?style=flat)](http://stackoverflow.com/questions/tagged/reportportal)
[![GitHub contributors](https://img.shields.io/badge/contributors-102-blue.svg)](https://reportportal.io/community)
[![Docker Pulls](https://img.shields.io/docker/pulls/reportportal/service-api.svg?maxAge=25920)](https://hub.docker.com/u/reportportal/)
[![License](https://img.shields.io/badge/license-Apache-brightgreen.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Build with Love](https://img.shields.io/badge/build%20with-❤%EF%B8%8F%E2%80%8D-lightgrey.svg)](http://reportportal.io?style=flat)

> ☝️ Before starting, ensure to create a [backup of ReportPortal](https://reportportal.io/docs/installation-steps-advanced/BackupRestoreGuide/)

# Migration to 25.1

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
