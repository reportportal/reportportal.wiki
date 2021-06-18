<h1>Migration from versions 4.3 to 5.3</h1>
<details>
<div> 
<p> For such kind of migration, it is required firstly to migrate from version 4.3 to <a href= "https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5"> version 5.0 </a> . And after that, you can perform a migration from version 5.0 to version 5.3. <p/>
</div> 
</details>


# Migration from version 5.0 to 5.4
<details>
For such kind migration, you can use the same flow as for migration from version 5.1 (5.2, 5.3) to 5.4.
But please perform the important actions described below.

>**Important:** We are constantly improving ReportPortal. And in version 5.1 we have changed a way we encrypt your personal data. Please be aware, that for successful interaction with version 5.1 you need to change a password at the first login.
>
> For that, system admins should:
> - Generate a hash for new passwords of `superadmin` and `default` [here](https://bcrypt-generator.com/)
> - Add `hash` to `password` field into the script (default hashed passwords added below):
> ```sql
>     UPDATE users
>     SET password = 'a0$vhlxLsj.HcuQVrbRTmOu6OOjTYK/ZeiLTKEA2Sf5JOaxZ98/KHGem'
>     WHERE login = 'superadmin';
>     UPDATE users
>     SET password = 'a0$WS7BhDl4caORMzBQz7y9zeF.iwLr87OipoubI5oo0D7OQ1qIZN8Jm'
>     WHERE login = 'default';
> ```
> - Run the script in database console
> - (!) Configure E-mail server *(if it isn`t configured)*
>
> Other users should:
> - Click on 'Forgot password' on the Login page
> - Fill and submit the form
> - Login ReportPortal with a new password (received in email)

***
>**Important 2:** In version 5.3 we present an improved ML Analyzer. Before using it you need to regenerate the index in Elastic Search. For that, Admin or Project Manager should:
> - Open project in ReportPortal
> - Open Auto-Analysis Settings 
> - Click on the button "Generate Index"
> - Wait for the letter "Index generation has been finished"
>
> **This procedure doesn`t affect your previous investigations.**
***
>**Important 3:** History
> We have changed a mechanism for the History line and History table since version 5.1. It may affect you History for previous results. If you want to return the previous History, you need to add the env variable during deployment. For more details, please check [documentation](https://reportportal.io/docs/History-of-launches%3Ehistory-table-test-case-id-or-unique-id). 
</details>


# Migration from version 5.3 to 5.4

>**Important 1:**  In the version 5.4 a new services for job handling has been added, please consider it during update your instance to the latest version.

>**Important 2:** As far as in 5.4 logic of data retention jobs has been re-written from scratch, migration time for big DB from previous versions to 5.4 can take a few hours.
>
> For instance
> 
> DB size - 40 GB - less then 1 hour
> DB size - 800  Gb -  16 hours


>**Important 2:** In the version 5.4 we have added improvements for ML Analyzer. Before using it please regenerate the index in Elastic Search. 
For that, Admin or Project Manager should:
> - Open project in ReportPortal
> - Open Auto-Analysis Settings 
> - Click on the button "Generate Index"
> - Wait for the letter "Index generation has been finished"
>
> **This procedure doesn`t affect your previous investigations.**



## Migration with Docker
**0.** Make sure that you have made a [backup of your current version](https://reportportal.io/docs/Deploy-with-Docker%3Eupdating-reportportal-with-docker).

**1.** Update services  versions in your existing docker-compose.yml file (the latest version 5.3):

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

The second step is update or redeploy the application using the following commands: 

#### 2. Update the application  

> If you use PostgreSQL Helm chart  

```sh
helm upgrade -f reportportal/values.yaml --set --set postgresql.SecretName=<db_chart_name>-postgresql,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

> If you use Amazon RDS PostgreSQL instance / Azure Database for PostgreSQL / (an external database)

```sh
helm upgrade -f reportportal/values.yaml --set postgresql.endpoint.password=<postgresql_dbuser_password>,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

#### 3. Redeploy the application

Delete the current ReportPortal helm release

> For helm 2

```sh
helm delete --purge reportportal
```

> For helm 3

```sh
helm delete reportportal
```

Create a new Reportportal helm package

```sh
helm package ./reportportal/
```

Install new version

> If you use PostgreSQL Helm chart  

```sh
helm install reportportal/values.yaml --set --set postgresql.SecretName=<db_chart_name>-postgresql,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

> If you use Amazon RDS PostgreSQL instance / Azure Database for PostgreSQL / (an external database)

```sh
helm install reportportal/values.yaml --set postgresql.endpoint.password=<postgresql_dbuser_password>,rabbitmq.SecretName=<rabbitmq_chart_name>-rabbitmq-ha <reportportal_chart_name> ./reportportal-5.tgz
```

#### IMPORTANT  

Before you start updating your application, please check release notes at the [reportportal wiki](https://github.com/reportportal/reportportal/wiki)!  
Sometimes, ReportPortal update may require recreation / cleaning of its dependencies (e.g. RabbitMQ), or any other additional actions. 