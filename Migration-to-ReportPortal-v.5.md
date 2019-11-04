# Migration without saving data
  Simply use new versions of ReportPortal services. Can be found [here](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml).
# Settings migration
  Migration of projects, users, server settings only. Bug tracking systems configurations, launches, items, logs are ignored.
  If ReportPortal is going to be deployed in Docker there can be used the next [docker-compose ](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml) file. It contains a different service [(reportportal/clear-migrations)](https://cloud.docker.com/u/reportportal/repository/docker/reportportal/clear-migrations) with initial sql scripts without default projects and a service [(reportportal/settings-migration)](https://cloud.docker.com/u/reportportal/repository/docker/reportportal/settings-migration) that will migrate users, projects and settings from MongoDb to PostgreSQL. Nothing should be done except running docker-compose up. Migration of such data is pretty fast comparing to the full migration.
*** 
### Useful environment variables

| **Environment variable**    | **Description**       |
|----------------------|-------------------------------|
| RP_USER_KEEPFROM     |Keep users from last login date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_POOL_COREPOOLSIZE |Core pool size of task executor. Default 6|
| RP_POOL_MAZPOOLSIZE  |Max pool size of task executor. Default 8 |
| RP_MONGODB_URI       |MongoDB URI|
| RP_DB_URL          |PostgreSQL URL  |
| RP_DB_USER                 | PostgreSQL user |
| RP_DB_PASS                 | PostgreSQL password |
| RP_MINIO_ENDPOINT                |Minio storage endpoint |
| RP_MINIO_ACCESSKEY        |Minio storage access key|
| RP_MINIO_SECRETKEY               |Minio storage secret key|

# Full data migration