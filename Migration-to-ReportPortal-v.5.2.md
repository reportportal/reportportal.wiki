# Migration from versions 4.х to 5.2
For such kind of migration, it is required firstly to migrate from version 4.0 to version 5.0. And after that, you can perform a migration from version 5.0 to version 5.2.
Details https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5

# Migration from version 5.0 to 5.2
Please investigate firstly instruction for migration on 5.1 and then back
https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5.1

# Migration from version 5.1 to 5.2
## Migration with Docker
**0.** Make sure that you have made a [backup of your current version](https://reportportal.io/docs/Deploy-with-Docker%3Eupdating-reportportal-with-docker).

**1.** Update services  versions in your existing docker-compose.yml file (the latest version 5.2):

>**Note:** use your existing docker-compose.yml file, compare it with the [new one](https://github.com/reportportal/reportportal/blob/master/docker-compose.yml) and make necessary changes.

**2.** Update ReportPortal using the following command:
`docker-compose -p reportportal up -d --force-recreate`


## Migration with Kubernetes

Generally, updating ReportPortal in Kubernetes is a two step process.  

#### 1. Update values.yaml

In the first step, your helm chart values.yaml file should be updated with the latest version of services (see values `repository` and `tag`).  

The following services should be taken into consideration:  
- serviceindex
- uat
- serviceui
- serviceapi
- migrations
- serviceanalyzer  

#### 2. Update the application  

The second step is update / redeploy the application using the following commands:  

> If you use PostgreSQL Helm chart  

```sh
helm upgrade -f reportportal/values.yaml --set --set postgresql.SecretName=<db_chart_name>-postgresql,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

> If you use Amazon RDS PostgreSQL instance / Azure Database for PostgreSQL / (an external database)

```sh
helm upgrade -f reportportal/values.yaml --set postgresql.endpoint.password=<postgresql_dbuser_password>,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

#### IMPORTANT  

Before you start updating your application, please check release notes at the [reportportal wiki](https://github.com/reportportal/reportportal/wiki)!  
Sometimes, ReportPortal update may require recreation / cleaning of its dependencies (e.g. RabbitMQ), or any other additional actions.  