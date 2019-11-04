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
| RP_POOL_MAXPOOLSIZE  |Max pool size of task executor. Default 8 |
| RP_MONGODB_URI       |MongoDB URI|
| RP_DB_URL          |PostgreSQL URL  |
| RP_DB_USER                 | PostgreSQL user |
| RP_DB_PASS                 | PostgreSQL password |
| RP_MINIO_ENDPOINT                |Minio storage endpoint |
| RP_MINIO_ACCESSKEY        |Minio storage access key|
| RP_MINIO_SECRETKEY               |Minio storage secret key|

# Full data migration

For full data migration it is needed to be made some additional steps after settings migration. ReportPortal is now ready to use. BTS configuration and posted or linked issues are migrated only if plugins are uploaded. To upload them they are needed to be installed in Administrate menu by user with Admin role. Sources can be find here: [JIRA](https://dl.bintray.com/epam/reportportal/com/epam/reportportal/plugin-bts-jira/5.0.0-RC-1/:plugin-bts-jira-5.0.0-RC-1-all.jar) and [RALLY](https://dl.bintray.com/epam/reportportal/com/epam/reportportal/plugin-bts-rally/5.0.0-RC-1/:plugin-bts-rally-5.0.0-RC-1-all.jar) 

To run data migration use the next [docker-compose](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml). 
### Attention!
For data migration services is needed at least 8GB RAM.
While data is migrating it is not recommended to use ReportPortal. For faster migration all db indexes are temporary removed. Queries of retrieving launches are extremely low while migration. 
For 1.5TB MongoDB database estimated migration duration is ... To improve migration time can be used some Postgres official [Performance Tips](https://www.postgresql.org/docs/12/populate.html).

Environment variables from settings migration are applied as well. Also, there are some addition environment variables:

| **Environment variable** | **Description**       |
|--------------------------|-------------------------------|
| RP_LAUNCH_KEEPFROM       |Keep launches from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_TEST_KEEPFROM         |Keep test from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_LOG_KEEPFROM          |Keep logs from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_ATTACH_KEEPFROM       |Keep attachments from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|