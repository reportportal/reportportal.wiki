# About ReportPortal v5

 ReportPortal v5 introduces a number of huge differences comparing to previous versions:
* Consul is removed
* MongoDB is replaced with Postgres 12
* RabbitMQ is introduced as a bus between client and api
* RabbitMQ is introduced as a bus for services inner communication
* Kubernetes support is introduced
* Binary (File) data storage has been decoupled from database. The following options are available: **Filesystem** (_Binary data is stored in directories on the local filesystem_), **Minio** (_[MinIO](https://min.io) High Performance Object Storage_)

# Data migration
## Before migration
  
## Clear deployment without data migration. 
  Deploy ReportPortal using updated [docker-compose.yml](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml) file. There are some difference comparing to v.4. Service consul is removed. Http communication between services replaced with RabbitMQ. MongoDB is fully replaced with PostgreSQL 12. Changed an approach of binary data storing. There are two ways of binary data storing are now supported. 
1. Filesystem. Binary data is stored in directories on the local filesystem.
2. [MinIO](https://min.io) High Performance Object Storage

To configure it is used next environment variables:

| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_BINARYSTORE_TYPE            |('filesystem', 'minio')|
| RP_BINARYSTORE_PATH            |Only for filesystem. Relative path to binary data inside container|
| RP_BINARYSTORE_MINIO_ENDPOINT  |Minio endpoint|
| RP_BINARYSTORE_MINIO_ACCESSKEY |Minio access key|
| RP_BINARYSTORE_MINIO_SECRETKEY |Minio secret key |

The next variables are used to configure RabbitMQ server:

| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_AMQP_ADDRESSES              |RabbitMQ server address|
| RP_AMQP_API-ADDRESSES          |RabbitMQ management address |
| RP_AMQP_QUEUES                 |Size of queues for Async reporting. Default is 10|
| RP_AMQP_QUEUESPERPOD           |Only for cluster deploy|

The next variables are used to configure PostgreSQL server: 
 
| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_DB_URL                      |PostgreSQL server URL|
| RP_DATASOURCE_MAXIMUMPOOLSIZE  |Connections opened to the server|

# Initial data migration
Migration to version 5 is 
Deployment with initial data migration includes Projects, Users, Server settings, Auth configs, Filters, Widgets, Dashboard migrated from ReportPortal v.4

## Docker deployment
To deploy ReportPortal in docker with initial data migration should be used the next [docker-compose ](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml) file. It uses a little bit different initial database scripts. Also it includes an addition service (settings-migration) that migrates data.
The service needs for about 8GB RAM and is automatically removed after executing. 
The next variables are used to configure the settings-migration:

| **Environment variable**       | **Description**       |
|--------------------------------|-------------------------------|
| RP_DB_URL                      |PostgreSQL server URL|
| RP_DATASOURCE_MAXIMUMPOOLSIZE  |Connections opened to the server|
| RP_POOL_COREPOOLSIZE           |Core pool size of settings-migration task executor. Default 6|
| RP_POOL_MAXPOOLSIZE            |Max pool size of settings-migration task executor. Default 8 |
| RP_MONGODB_URI                 |MongoDB URI to running Mongo server with ReportPortal v.4 data|
| RP_MONGODB_DATABASE            |The name of ReportPortal database in MongoDB|
| RP_USER_KEEPFROM               |Keeps users from last login date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_BINARYSTORE_TYPE              |(filesystem, minio) |
| RP_BINARYSTORE_MINIO_ENDPOINT                |Minio storage endpoint |
| RP_BINARYSTORE_MINIO_ACCESSKEY               |Minio storage access key|
| RP_BINARYSTORE_MINIO_SECRETKEY               |Minio storage secret key|
| RP_BINARYSTORE_PATH               |Only for filesystem type. Path inside settings-migration container for storing data. It should be mapped to the filesystem outside docker, so the api can be mapped on the same directory to find files|
| RP_BINARYSTORE_CONATINER_PATH               |Only for filesystem type. Path inside api container. This path is stored in database. Should be equals to RP_BINARYSTORE_PATH in api service|

## Following migration status

The status of settings migration can be retrieved from setting-migration logs or from PostgreSQL database table. 

* **batch_job_execution** - contains the whole job status
* **batch_step_execution** - contains each step status 

More information about tables can be found [here](https://docs.spring.io/spring-batch/docs/current/reference/html/schema-appendix.html).

# Full data migration

For full data migration it is needed to be made some additional steps after settings migration. ReportPortal is now ready to use. BTS configuration and posted or linked issues are migrated only if plugins are uploaded. To upload them they are needed to be installed in Administrate menu by user with Admin role. Sources can be find here: [JIRA](https://dl.bintray.com/epam/reportportal/com/epam/reportportal/plugin-bts-jira/5.0.0-RC-1/:plugin-bts-jira-5.0.0-RC-1-all.jar) and [RALLY](https://dl.bintray.com/epam/reportportal/com/epam/reportportal/plugin-bts-rally/5.0.0-RC-1/:plugin-bts-rally-5.0.0-RC-1-all.jar) 

To run data migration use the next [docker-compose](https://github.com/reportportal/reportportal/blob/master/docker-compose-v5.yml). 
### Attention!
For data migration services is needed at least 8GB RAM.
While data is migrating it is not recommended to use ReportPortal. For faster migration all db indexes are temporary removed. Queries of retrieving launches are extremely low while migration. 
For 1.5TB MongoDB database estimated migration duration is ...

Environment variables from settings migration are applied as well. Also, there are some addition environment variables:

| **Environment variable** | **Description**       |
|--------------------------|-------------------------------|
| RP_LAUNCH_KEEPFROM       |Keep launches from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_TEST_KEEPFROM         |Keep test from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|
| RP_LOG_KEEPFROM          |Keep logs from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30' |
| RP_ATTACH_KEEPFROM       |Keep attachments from date in ISO_LOCAL_DATE (yyyy-MM-dd). Example: '2019-03-30'|