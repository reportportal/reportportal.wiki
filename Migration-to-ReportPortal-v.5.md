# About ReportPortal v.5

 ReportPortal v5 introduces a number of huge differences comparing to previous versions:
* Consul is removed
* MongoDB is replaced with Postgres 12
* RabbitMQ is introduced as a bus between client and api
* RabbitMQ is introduced as a bus for services inner communication
* Kubernetes support is introduced
* Binary (File) data storage has been decoupled from database. The following options are available: **Filesystem** (_Binary data is stored in directories on the local filesystem_), **Minio** (_[MinIO](https://min.io) High Performance Object Storage_)

# Deploying ReportPortal v.5
* [1. Clear deployment without data migration from v.4 ](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5#1-clear-deployment-without-data-migration-from-v4)
* [2. ReportPortal configuration migration](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5#2-reportportal-configuration-migration)
  * [2.1. Full data migration ](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5#21-full-data-migration)


  
## 1. Clear deployment without data migration from v.4 
  Deploy ReportPortal using a new [docker-compose.yml](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml) file. Minio is used as a data store by default.


### Binary (file) data configuration

| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_BINARYSTORE_TYPE            |('filesystem', 'minio')|
| RP_BINARYSTORE_PATH            |Only for filesystem. Relative path to binary data inside container|
| RP_BINARYSTORE_MINIO_ENDPOINT  |Minio endpoint|
| RP_BINARYSTORE_MINIO_ACCESSKEY |Minio access key|
| RP_BINARYSTORE_MINIO_SECRETKEY |Minio secret key |

### RabbitMQ server configuration

| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_AMQP_ADDRESSES              |RabbitMQ server address|
| RP_AMQP_API-ADDRESSES          |RabbitMQ management address |
| RP_AMQP_QUEUES                 |Size of queues for Async reporting. Default is 10|
| RP_AMQP_QUEUESPERPOD           |Only for cluster deploy|

### PostgreSQL configuration 
 
| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_DB_URL                      |PostgreSQL server URL|
| RP_DATASOURCE_MAXIMUMPOOLSIZE  |Connections opened to the server. 27 by default|

## 2. ReportPortal configuration migration

* Migration includes Projects, Users, Server settings, Auth configs, Dashboard, Widgets, Filters of ReportPortal v.4. 
* Does **NOT** include Launches/Items/Logs/Attachments.

The following steps should be done to migrate configuration:
1. Running MongoDB with ReportPortal v.4 data
2. Running at least PostgreSQL and Minio from [docker-compose.yml](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml)
3. Properly configured 'server-migration' service from [docker-compose.yml](https://github.com/pbortnik/data-migration/blob/settings-migration/docker-compose.yml)

### Migration service configuration
| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_DB_URL (required)                      |PostgreSQL server URL|
| RP_USER_KEEPFROM (required)              |Keeps users from last login date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_MONGODB_URI (required)                 |MongoDB URI to MongoDB server|
| RP_DATASOURCE_MAXIMUMPOOLSIZE  |Connections opened to the server|
| RP_POOL_COREPOOLSIZE           |Core pool size of service task executor. Default 6|
| RP_POOL_MAXPOOLSIZE            |Max pool size of service task executor. Default 8 |
| RP_MONGODB_DATABASE            |ReportPortal database name in MongoDB|
| RP_BINARYSTORE_TYPE              |(filesystem, minio) |
| RP_BINARYSTORE_MINIO_ENDPOINT                |Minio storage endpoint |
| RP_BINARYSTORE_MINIO_ACCESSKEY               |Minio storage access key|
| RP_BINARYSTORE_MINIO_SECRETKEY               |Minio storage secret key|
| RP_BINARYSTORE_PATH               |Only for filesystem type. Path inside settings-migration container for storing data. It should be mapped to the filesystem outside docker, so the api can be mapped on the same directory to find files|
| RP_BINARYSTORE_CONATINER_PATH               |Only for filesystem type. Path inside api container. This path is stored in database. Should be equals to RP_BINARYSTORE_PATH in api service|

Execute [docker-compose.yml](https://github.com/pbortnik/data-migration/blob/settings-migration/docker-compose.yml). It deploys ReportPortal v5 and runs a migration service. Configuration migration is pretty fast. Take the [following steps](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#following-migration-status) to make sure that migration is finished.

## 2.1 Full data migration 
Includes [configuration](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#reportportal-configuration-only) + Launches/Items/Logs/Attachments.

### IMPORTANT
* Migration service needs at least 8GB of RAM.
* It's highly recommended to make a MongoDB backup before migration. Data migration service makes some changes to MongoDB. It creates several indexes and an additional collection.
* It is recommended to stop service-api to speed up data migration.
* Using ReportPortal is not recommended while migration. ReportPortal is extremely slow now cause PostgreSQL indexes are temporary removed till the end of migration.
* Reporting is not recommended. It may cause conflicts.   
* Specify date form which data will be migrated using [env variables](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#data-migration-configuration).
* Be prepared for pretty long migration. It takes for about ... to migrate 1.5TB database at 8-core machine.

The following steps should be done for data migration:
1. [Configuration](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#reportportal-configuration-only) migration must be finished.
2. Properly configured data-migration migration service from [docker-compose.yml](https://github.com/pbortnik/data-migration/blob/data-migration/docker-compose.yml) 
 
### Data migration configuration

[Migration service configuration](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#migration-service-configuration) +

| **Environment variable** | **Description**       |
|--------------------------|-------------------------------|
| RP_LAUNCH_KEEPFROM (required)         |Keep launches from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_TEST_KEEPFROM (required)           |Keep test from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_LOG_KEEPFROM (required)            |Keep logs from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_ATTACH_KEEPFROM (required)         |Keep attachments from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|

Execute [docker-compose.yml](https://github.com/pbortnik/data-migration/blob/data-migration/docker-compose.yml). It runs a data-migration service. Take the [following steps](https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5/_edit#following-migration-status) to make sure that migration is finished.

## Checking migration status
1. Service stops after migration finished.
2. Check migration status in **batch_job_execution** - table in PostgreSQL 
3. Check migration status for each step (e.g. Launch) in **batch_step_execution** - table in PostgreSQL 
More information about tables can be found [here](https://docs.spring.io/spring-batch/docs/current/reference/html/schema-appendix.html).