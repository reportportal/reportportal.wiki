# Migration from ReportPortal 26.0 to 26.1 (Docker Compose)

![ReportPortal Migration](https://private-user-images.githubusercontent.com/106231727/707473505-e6c7f45f-a104-453b-8d0f-f31551bbc330.jpg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTUxMDY1NzUsIm5iZiI6MTc5NTEwNjI3NSwicGF0aCI6Ii8xMDYyMzE3MjcvNzA3NDczNTA1LWU2YzdmNDVmLWExMDQtNDUzYi04ZDBmLWYzMTU1MWJiYzMzMC5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMTE5JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTExOVQxNjM3NTVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04ODM0ZTI4M2Q4MjQ0NGI3YjEyMWE1MGZhNTkzODg4MmU5OTViMGQ1ODdjM2Y4OGY4ODRmYTU4M2RlMDU1MWVmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZqcGVnIn0.5cVBdrvkFEOkW4jktEwRJfCcwRJtGy1omDB8O6CW0Sc)

This guide is for administrators moving a Docker Compose installation from ReportPortal 26.0 to 26.1. Read [Breaking Changes](#breaking-changes) first.

## Contents

- [Pick Your Path](#pick-your-path)
- [Breaking Changes](#breaking-changes)
- [What Changed](#what-changed)
- [Prerequisites](#prerequisites)
- [Option A: Filesystem Storage](#option-a-filesystem-storage)
- [Option B: S3-Compatible Storage](#option-b-s3-compatible-storage)
- [Option C: Amazon S3](#option-c-amazon-s3)
- [Post-Migration Verification](#post-migration-verification)
- [Rollback Procedure](#rollback-procedure)
- [Known Limitations](#known-limitations)

## Pick Your Path

Choose the migration path based on your current storage configuration:

| Your 26.0 Setup | What You Do | Where |
|-----------------|-------------|-------|
| Filesystem storage (`./data/storage`) | Update `.env` and run `docker compose up -d --remove-orphans`. No data copy | [Option A](#option-a-filesystem-storage) |
| External MinIO, SeaweedFS, Ceph RGW, or another S3-compatible storage (`multi` mode) | Change `minio` to `s3-compatible` and copy inside the store | [Option B](#option-b-s3-compatible-storage) |
| External S3-compatible storage (`single` mode) | Change `minio` to `s3-compatible`. No copy | [Option B](#option-b-s3-compatible-storage) |
| Amazon S3 | Change `s3` to `aws-s3`. No copy | [Option C](#option-c-amazon-s3) |

## Breaking Changes

Read this section before you change anything. Each item can make existing files unreachable or stop the release from upgrading.

1. UAT service removed. The standalone `uat` service is removed in 26.1. `service-api` now handles authentication. The token endpoint moves from `/uat/sso/oauth/token` to `/api/sso/oauth/token`. Docker Compose automatically removes the orphaned container with the `--remove-orphans` flag.

2. Index service removed. The `index` service is removed in 26.1. Use `--remove-orphans` to clean up the old container.

3. The superadmin login changes. In 26.1 the built-in `superadmin` account is renamed to `admin@reportportal.internal`. Sign in with the new name. Scripts that use `superadmin` as the login must change too.

4. Storage type values changed. `DATASTORE_TYPE: minio` becomes `DATASTORE_TYPE: s3-compatible`. `DATASTORE_TYPE: s3` becomes `DATASTORE_TYPE: aws-s3`. `DATASTORE_TYPE: filesystem` is unchanged.

5. The `multi` object layout changed for S3-compatible storage. In 26.0, `multi` means one bucket per project (`prj-<projectId>`). In 26.1, `multi` keeps the same names but as folders inside the default bucket (`rp-bucket/prj-<projectId>/...`). 26.1 does not read the 26.0 buckets. Existing data must be copied into the new layout. Filesystem storage is not affected.

Compared releases:

|                        | 26.0                                     | 26.1                                                            |
| ---------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| Service images         | `service-api`, `service-jobs` 5.15.x     | `6.0.0`                                                         |
| `DATASTORE_TYPE`       | `minio`, `s3`, `filesystem`              | `s3-compatible`, `aws-s3`, `filesystem`                         |
| Default bucket mode    | `multi` (one bucket per project)         | `multi` (folders in one bucket), `single` also supported        |
| Superadmin login       | `superadmin`                             | `admin@reportportal.internal`                                   |
| Token endpoint         | `/uat/sso/oauth/token`                   | `/api/sso/oauth/token`                                          |

## Prerequisites

### Backup Your Data

```bash
# Backup PostgreSQL database
docker compose up -d postgres
docker exec reportportal-postgres-1 pg_dump -U rpuser reportportal > backup-26.0-$(date +%Y%m%d).sql

# Backup storage (if using filesystem)
tar -czf storage-backup-26.0-$(date +%Y%m%d).tar.gz ./data/storage/
```

### Update Git Repository

```bash
# Fetch latest changes
git fetch origin

# Switch to 26.1 release tag
git checkout 26.1
```

## Option A: Filesystem Storage

Use this when 26.0 used filesystem storage (`./data/storage`). The storage structure is identical in both releases, so no data copy is needed.

### Step 1: Update .env File

Edit your `.env` file and update the service versions:

```bash
# Before (26.0.7)
API_VERSION=5.15.2
JOBS_VERSION=5.15.2
UI_VERSION=5.15.2
MIGRATIONS_VERSION=5.15.2
ANALYZER_VERSION=5.15.2

# After (26.1)
API_VERSION=6.0.0
JOBS_VERSION=6.0.0
UI_VERSION=6.0.0
MIGRATIONS_VERSION=6.0.0
ANALYZER_VERSION=6.0.0
```

Storage configuration remains unchanged:

```bash
# x-storage section in docker-compose.yml
DATASTORE_TYPE: filesystem
DATASTORE_PATH: /data/storage
```

### Step 2: Update Docker Compose

```bash
# Pull new images
docker compose pull

# Start services with --remove-orphans to clean up UAT and Index
docker compose up -d --remove-orphans

# Check service status
docker compose ps
```

### Step 3: Monitor Migration

```bash
# Watch migrations
docker compose logs -f migrations

# Wait for migrations to complete (look for "Migration completed successfully")

# Check API logs
docker compose logs -f api

# Check Jobs logs
docker compose logs -f jobs
```

### Step 4: Verify Services

```bash
# Check all services are healthy
docker compose ps

# Expected output:
# - postgres: healthy
# - rabbitmq: healthy
# - opensearch: healthy
# - api: healthy
# - jobs: healthy
# - ui: healthy
# - analyzer: healthy
# - gateway: healthy
# - migrations: exited (0)
# - uat: NOT PRESENT (removed)
# - index: NOT PRESENT (removed)
```

### Step 5: Verify Data

1. Access UI: http://localhost:8080
2. Login: Use `admin@reportportal.internal` (not `superadmin`)
3. Check existing launches: Verify launches from 26.0 are visible
4. Download attachments: Confirm attachments can be downloaded
5. Test integrations: Verify integration connections work

## Option B: S3-Compatible Storage

Use this when you run the object store yourself and keep it: external MinIO, SeaweedFS, Ceph RGW, or another S3 API (26.0 `DATASTORE_TYPE: minio`, or `s3` with a custom endpoint). The store stays where it is. You change the values, and for `multi` you copy inside the store.

**Important:** In 26.0, `multi` means one bucket per project (`prj-<projectId>`). In 26.1, `multi` keeps the same names but as folders inside the default bucket (`rp-bucket/prj-<projectId>/...`). 26.1 does not read the 26.0 buckets. Existing data must be copied into the new layout.

### Migration Paths

Choose based on your 26.0 configuration:

- **Multi-bucket mode** (`DATASTORE_BUCKETPREFIX: prj-`): Follow steps 1-6 below to copy buckets into folders
- **Single-bucket mode** (`RP_FEATURE_FLAGS: singleBucket`): Skip to Step 5, no data copy needed

### Step 1: Backup

```bash
# Backup PostgreSQL database
docker compose exec postgres pg_dump -U rpuser reportportal > backup-26.0.7.sql

# Save current configuration
cp docker-compose.yml docker-compose.yml.backup
cp .env .env.backup
```

### Step 2: Update Configuration Files

Edit `docker-compose.yml` in the `x-storage` section:

```yaml
x-storage: &storage-environment
  # Change from 'minio' to 's3-compatible'
  DATASTORE_TYPE: s3-compatible
  
  # Endpoint (host:port, no http:// or https://)
  DATASTORE_ENDPOINT: "minio:9000"
  
  # Region (can be empty for MinIO)
  DATASTORE_REGION: ""
  
  # Credentials
  DATASTORE_ACCESSKEY: ${STORAGE_ACCESSKEY-rpuser}
  DATASTORE_SECRETKEY: ${STORAGE_SECRETKEY-rppassword}
  
  # Bucket configuration - keep the same as 26.0
  DATASTORE_DEFAULTBUCKETNAME: rp-bucket
  DATASTORE_BUCKETPREFIX: prj-
  DATASTORE_BUCKETPOSTFIX: ""
  RP_INTEGRATION_SALT_PATH: keystore
```

Update `.env` file:

```bash
API_VERSION=6.0.0
JOBS_VERSION=6.0.0
UI_VERSION=6.0.0
MIGRATIONS_VERSION=6.0.0
ANALYZER_VERSION=6.0.0
```

### Step 3: Stop Services (Multi-bucket only)

Stop ReportPortal so nothing writes during the copy:

```bash
docker compose stop api jobs analyzer
```

### Step 4: Copy Data Inside Object Store (Multi-bucket only)

For MinIO running in Docker Compose:

```bash
# Install MinIO client (mc) if not already installed
# macOS: brew install minio/stable/mc
# Linux: wget https://dl.min.io/client/mc/release/linux-amd64/mc && chmod +x mc

# Configure MinIO alias (adjust credentials if you changed them)
mc alias set myminio http://localhost:9000 rpuser miniopassword

# Create the default bucket if it doesn't exist
mc mb --ignore-existing myminio/rp-bucket

# Copy all buckets into folders inside rp-bucket
# This mirrors prj-1, prj-2, prj-users, prj-keystore, etc. into rp-bucket/
mc mirror --preserve --exclude "rp-bucket/*" myminio/ myminio/rp-bucket/

# Move existing rp-bucket contents (plugins) into rp-bucket/rp-bucket/
mc mirror --preserve --exclude "rp-bucket/*" myminio/rp-bucket myminio/rp-bucket/rp-bucket
```

For external S3-compatible storage:

```bash
# Configure your external storage
mc alias set mystore https://s3.example.com:443 <access-key> <secret-key>

# Create the default bucket if it doesn't exist
mc mb --ignore-existing mystore/rp-bucket

# Copy all buckets into folders inside rp-bucket
mc mirror --preserve --exclude "rp-bucket/*" mystore/ mystore/rp-bucket/

# Move existing rp-bucket contents (plugins) into rp-bucket/rp-bucket/
mc mirror --preserve --exclude "rp-bucket/*" mystore/rp-bucket mystore/rp-bucket/rp-bucket
```

**Important:** Verify the integration salt was copied. The API reads the integration salt once, at start. If the API does not find it, it generates a new one and existing integration secrets in the database can no longer be decrypted.

```bash
# For MinIO
mc stat myminio/rp-bucket/prj-keystore/secret-integration-salt

```

What this does:

- Converts `prj-1` bucket to `rp-bucket/prj-1/` folder
- Converts `prj-keystore` bucket to `rp-bucket/prj-keystore/` folder
- Converts `prj-users` bucket to `rp-bucket/prj-users/` folder
- Moves plugins from `rp-bucket/` to `rp-bucket/rp-bucket/`

Storage layout after copy:

```
rp-bucket/
├── prj-1/
│   └── 2026-11/
│       └── <launch-uuid>/
│           └── <attachment-files>
├── prj-2/
│   └── ...
├── prj-keystore/
│   └── secret-integration-salt
├── prj-users/
│   └── <user-photos>
└── rp-bucket/
    └── <plugin-jars>
```

### Step 5: Deploy 26.1

```bash
# Pull new images
docker compose pull

# Start services (removes UAT and Index containers)
docker compose up -d --remove-orphans

# Monitor migrations
docker compose logs -f migrations

# Wait for migrations to complete
docker compose logs migrations | grep "Migration completed successfully"
```

### Step 6: Restart API and Jobs

This is required. The API reads the integration salt once, at start, so it must be restarted to use the copied salt. Restarting Jobs is harmless.

```bash
docker compose restart api jobs

# Wait for services to be healthy
docker compose ps
```

### Step 7: Verify

Check services are running:

```bash
docker compose ps
# All services should show "Up" and "healthy"
```

Sign in to UI:

- URL: http://localhost:8080
- Username: `admin@reportportal.internal` (changed from `superadmin`)
- Password: Your existing superadmin password

Verify attachments:

- Open a launch that had attachments in 26.0
- Click on an attachment to download it
- Verify it opens correctly

Test integrations:

- Go to Project Settings, Integrations
- Click "Test Connection" on an existing integration
- Should succeed (confirms old salt is working)

Check storage structure:

```bash
# For MinIO
mc ls --recursive myminio/rp-bucket | head -20

# Should show:
# rp-bucket/prj-1/2026-11/...
# rp-bucket/prj-keystore/secret-integration-salt
# rp-bucket/prj-users/...
```

Check logs for errors:

```bash
docker compose logs api jobs | grep -i error
# Should show no storage-related errors
```

### Rollback

```bash
# Stop 26.1
docker compose down

# Restore database
docker compose up -d postgres
docker compose exec -T postgres psql -U rpuser reportportal < backup-26.0.7.sql

# Restore configuration
cp docker-compose.yml.backup docker-compose.yml
cp .env.backup .env

# Start 26.0.7
docker compose up -d
```

The copy only reads the old buckets. The old buckets stay untouched, so they are the rollback copy. For `multi`, the copy only created new folders, it did not delete the original buckets.

## Option C: Amazon S3

Use this when 26.0 used `DATASTORE_TYPE: s3` with `RP_FEATURE_FLAGS: singleBucket`. The bucket and the layout stay the same, so there is no copy.

### Step 1: Backup

```bash
# Backup PostgreSQL database
docker compose exec postgres pg_dump -U rpuser reportportal > backup-26.0.7.sql

# Save current configuration
cp docker-compose.yml docker-compose.yml.backup
cp .env .env.backup
```

### Step 2: Update Configuration Files

Edit `docker-compose.yml` in the `x-storage` section:

```yaml
x-storage: &storage-environment
  # Change from 's3' to 'aws-s3'
  DATASTORE_TYPE: aws-s3
  
  # AWS Region
  DATASTORE_REGION: us-east-1
  
  # Credentials (use IAM role if possible)
  DATASTORE_ACCESSKEY: ""
  DATASTORE_SECRETKEY: ""
  
  # Or with static credentials:
  # DATASTORE_ACCESSKEY: ${AWS_ACCESS_KEY_ID}
  # DATASTORE_SECRETKEY: ${AWS_SECRET_ACCESS_KEY}
  
  # Bucket name - keep the same as 26.0
  DATASTORE_DEFAULTBUCKETNAME: my-rp-bucket
  
  # Use single bucket mode - keep the same as 26.0
  RP_FEATURE_FLAGS: singleBucket
```

Update `.env` file:

```bash
API_VERSION=6.0.0
JOBS_VERSION=6.0.0
UI_VERSION=6.0.0
MIGRATIONS_VERSION=6.0.0
ANALYZER_VERSION=6.0.0
```

### Step 3: Deploy

```bash
# Pull new images
docker compose pull

# Start services
docker compose up -d --remove-orphans

# Monitor logs
docker compose logs -f migrations api jobs
```

### Step 4: Verify

Follow the same verification steps as Option A.

## Post-Migration Verification

### Service Health Check

```bash
# Check all containers are running
docker compose ps

# Check API health
curl http://localhost:8080/api/health

```

### Authentication Check

```bash
# Test new token endpoint
curl -X POST http://localhost:8080/api/sso/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password&username=admin@reportportal.internal&password=erebus&client_id=ui&client_secret=uiman"
```

### Data Verification

Via UI:

1. Login with `admin@reportportal.internal`
2. Navigate to existing project
3. Open a launch from 26.0
4. Verify attachments are visible and downloadable
5. Check that test logs display correctly

Via Database:

```bash
# Connect to database
docker exec -it reportportal-postgres-1 psql -U rpuser -d reportportal

# Check attachment records
SELECT COUNT(*) FROM attachment;

# Check projects
SELECT id, name FROM project;

# Exit
\q
```

Via Filesystem (if using filesystem storage):

```bash
# Check storage structure
docker exec reportportal-api-1 ls -la /data/storage/

# Check specific project attachments
docker exec reportportal-api-1 find /data/storage/prj-* -type f | head -20
```

### Integration Test

1. Go to Project Settings, Integrations
2. Test connection for existing integrations (Jira, Slack, etc.)
3. Verify integration secrets are decrypted correctly

### Analyzer Test

1. Run a new launch with failures
2. Check that analyzer processes the results
3. Verify ML models are accessible

## Rollback Procedure

If you encounter issues and need to rollback to 26.0:

### Step 1: Stop 26.1

```bash
docker compose down
```

### Step 2: Restore Database

```bash
# Start only PostgreSQL
docker compose up -d postgres

# Wait for it to be ready
sleep 10

# Drop current database
docker exec reportportal-postgres-1 psql -U rpuser -c "DROP DATABASE reportportal;"
docker exec reportportal-postgres-1 psql -U rpuser -c "CREATE DATABASE reportportal;"

# Restore backup
cat backup-26.0-YYYYMMDD.sql | docker exec -i reportportal-postgres-1 psql -U rpuser -d reportportal

# Stop database
docker compose down
```

### Step 3: Restore Configuration

```bash
# Checkout 26.0 branch/tag
git checkout 26.0.7

# Restore .env file
# (or manually edit to use 5.15.x versions)
```

### Step 4: Start 26.0

```bash
# Pull 26.0 images
docker compose pull

# Start services
docker compose up -d

# Verify
docker compose ps
```

## Known Limitations

### Analyzer Models

The analyzer looks for models at the same paths after upgrade. Existing models should work, but you may need to retrain if you encounter issues.

### Plugins

Both old and new plugin versions may coexist in `rp-bucket/`. This is harmless but can be cleaned up manually.

### User Accounts

Built-in `superadmin` account is renamed to `admin@reportportal.internal`. External users (LDAP, SAML) are not affected. API tokens remain valid.

### API Clients

Update any scripts or CI/CD integrations that use `/uat/sso/oauth/token` to `/api/sso/oauth/token`, or use `superadmin` username to `admin@reportportal.internal`.

### Storage Cleanup

For filesystem storage, old data remains in place. Monitor disk usage and implement cleanup policies as needed:

```bash
# Example: Delete attachments older than 90 days
find ./data/storage/prj-*/2024-* -type d -mtime +90 -exec rm -rf {} \;
```

## Troubleshooting

### Migrations Fail

```bash
# Check migration logs
docker compose logs migrations

# Common causes:
# - Database connection issues
# - Insufficient disk space
# - Corrupted database

# Solution: Restore backup and retry
```

### API Returns 500 Errors

```bash
# Check API logs
docker compose logs api

# Common causes:
# - Storage configuration incorrect
# - Database migration incomplete
# - Missing environment variables

# Check storage connectivity
docker exec reportportal-api-1 ls -la /data/storage/
```

### Attachments Return 404

```bash
# Check storage paths
docker exec reportportal-api-1 find /data/storage/prj-* -type f | head -10

# Check database records
docker exec reportportal-postgres-1 psql -U rpuser -d reportportal -c "SELECT id, file_name, file_id FROM attachment LIMIT 5;"

# Verify storage configuration in docker-compose.yml
```

### Login Fails

```bash
# Try new username
# Old: superadmin
# New: admin@reportportal.internal

# Check API logs for authentication errors
docker compose logs api | grep -i auth
```

### Issue: UAT or Index Containers Still Running

```bash
# Remove orphaned containers
docker compose down --remove-orphans

# Or manually remove
docker rm -f reportportal-uat-1 reportportal-index-1
```

## Migration Checklist

Use this checklist to track your migration progress:

**Pre-Migration**

- [ ] Backup PostgreSQL database
- [ ] Backup storage directory (if filesystem)
- [ ] Document current configuration
- [ ] Check current versions
- [ ] Review breaking changes

**Migration**

- [ ] Update git repository to 26.1 branch/tag
- [ ] Update `.env` file with new versions
- [ ] Update storage configuration (if needed)
- [ ] Pull new Docker images
- [ ] Run `docker compose up -d --remove-orphans`
- [ ] Monitor migration logs

**Verification**

- [ ] All services healthy
- [ ] UI accessible
- [ ] Login with new username works
- [ ] Existing launches visible
- [ ] Attachments downloadable
- [ ] Integrations working
- [ ] Analyzer functional

**Post-Migration**

- [ ] Update API client scripts
- [ ] Update CI/CD configurations
- [ ] Notify users of username change
- [ ] Monitor logs for errors
- [ ] Plan storage cleanup policy

**Cleanup** (after 1-2 weeks)

- [ ] Remove old backups
- [ ] Remove orphaned containers
- [ ] Clean up old plugin versions

## Getting Help

If you encounter issues during migration:

1. Check logs: `docker compose logs -f api jobs migrations`
2. Review this guide: Ensure all steps were followed
3. Check GitHub Issues: [reportportal/reportportal](https://github.com/reportportal/reportportal/issues)
4. Community Slack: [ReportPortal Slack](https://slack.epmrpp.reportportal.io/)
5. Documentation: [ReportPortal Docs](https://reportportal.io/docs/)

## Additional Resources

- [Kubernetes Migration Guide](https://github.com/reportportal/kubernetes/wiki/Migration-v26.1)
- [S3-Compatible Storage Configuration](https://github.com/reportportal/kubernetes/blob/feature/26.1/docs/s3-compatible-storage.md)
- [Release Notes](https://github.com/reportportal/reportportal/releases)
- [Docker Compose Configuration Reference](https://github.com/reportportal/reportportal/blob/develop/docker-compose.yml)

## Summary

For most Docker Compose users with filesystem storage:

1. Update `.env` file with new versions (6.0.0)
2. Run `docker compose up -d --remove-orphans`
3. Login with `admin@reportportal.internal`
4. Verify attachments work

Total downtime: ~5-10 minutes (during migrations)

Data migration: None needed for filesystem storage
