> **Status:** Archived  
> This guide applies to migrations to **ReportPortal v3.1**.  
> It is provided for historical reference only.

---

## Supported Migration Paths

- **To:** ReportPortal v3.1

> Earlier versions of ReportPortal v3 are not covered separately.  
> v3.1 represents the final and stable state of the v3 generation.

---

## Overview of Changes in v3.1

ReportPortal v3.1 introduced several architectural improvements focused on performance and resource usage:

- Migration from **Java-based services to Golang-based services**
- **Netflix Eureka removed**, replaced by **Consul**
- **Netflix Zuul gateway removed**, replaced by **Fabio** (Go-based reverse proxy / load balancer)
- Introduction of a new **service-index** component to handle:
  - Health check aggregation
  - 404 handling
  - Basic gateway-related logic

These changes significantly reduced memory consumption and improved startup time.

---

## Important Change: Docker Volume Handling

Prior to v3.1, example `docker-compose.yml` files used unnamed Docker volumes:

```yaml
volumes:
  reportportal-data:
```

This caused Docker to create anonymous volumes without explicit filesystem mapping.

Starting with v3.1, **explicit volume mappings to the host filesystem are strongly recommended**.

If you already use explicit filesystem mappings, you can skip the data volume migration steps and only perform a backup.

---

## Migration Procedure

### 1. Back up MongoDB

Create a database backup using `mongodump`:

```bash
mongodump --db reportportal --username <username> --password <password> --out ./rp_dump/
```

If `mongodump` is not installed locally, use a temporary container:

```bash
docker run --rm   -v $(pwd):/backup   --network reportportal_default   mongo   bash -c 'mongodump --db reportportal --host mongodb --out /backup/rp_dump/'
```

**Assumptions:**
- Docker Compose project name is `reportportal`
- MongoDB container name is `mongodb`
- Authentication is disabled or credentials are provided

---

### 2. Stop ReportPortal

```bash
docker-compose -p reportportal stop
```

---

### 3. Prepare local data directory

Create a directory for persistent data:

```bash
mkdir data
```

Copy MongoDB data from the existing container:

```bash
docker cp reportportal_mongodb_1:/data/db ./data/db
```

---

## Containers Upgrade

> The new `docker-compose.yml` stores persistent data in the directory where the command is executed.

### 1. Remove old containers and volumes

```bash
docker-compose -p reportportal rm
docker volume rm reportportal_reportportal-data
```

---

### 2. Replace docker-compose file

```bash
mv docker-compose.yml docker-compose.yml.old
wget https://raw.githubusercontent.com/reportportal/reportportal/3.1-prepare/docker-compose.yml
```

---

### 3. Start ReportPortal v3.1

```bash
docker-compose -p reportportal up -d
```

---

## Bug Tracking Integrations

Bug tracking integrations are **disabled by default** in v3.1.

Available integrations:

- Jira
- Rally

To enable them, uncomment the corresponding sections in `docker-compose.yml`, for example:

```yaml
jira:
  image: reportportal/service-jira:3.1.0
  environment:
    - RP_PROFILES=docker
  restart: always
```

---

## Notes

- This migration guide is **archived**
- ReportPortal v3.x is end-of-life
- For newer versions, refer to the latest ReportPortal migration documentation
