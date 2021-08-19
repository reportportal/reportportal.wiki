<details><Summary>Migration from versions 4.3 to 5.4</Summary>
<div> 
<p> For such kind of migration, it is required firstly to migrate from version 4.3 to <a href= "https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5"> version 5.0 </a> . And after that, you can perform a migration from version 5.0 to version 5.4. <p/>
</div> 
</details>

<details><Summary>Migration from version 5.0 to 5.4</Summary>
For such kind migration, you can use the same flow as for migration from version 5.1 (5.2, 5.3) to 5.4.
But please perform the important actions described below.

>**Important:** We are constantly improving ReportPortal. And in version 5.1 we have changed the way we encrypt your personal data. Please be aware, that for successful interaction with version 5.1 you need to change a password at the first login.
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
> We have changed a mechanism for the History line and History table since version 5.1. It may affect your History for previous results. If you want to return the previous History, you need to add the env variable during deployment. For more details, please check [documentation](https://reportportal.io/docs/History-of-launches%3Ehistory-table-test-case-id-or-unique-id). 
</details>


# Migration from version 5.1/5.2/5.3 to 5.4

>**Important 1:**  In version 5.4 a new service for job handling has been added, please consider it during update your instance to the latest version.

>**Important 2:** As far as in 5.4 logic of data retention jobs has been re-written from scratch, migration time for big DB from previous versions to 5.4 can take a few hours. Please ensure, that your server/cloud configuration is ok for long time migration.
>
> **Approximate estimations:**
> 
> DB size - 40 GB - less then 1 hour
>
> DB size - 800 GB -  16 hours

>**Important 3:** In version 5.4 we have added improvements for ML Analyzer. Before using it please regenerate the index in Elastic Search. 
For that, Admin or Project Manager should:
> - Open project in ReportPortal
> - Open Auto-Analysis Settings 
> - Click on the button "Generate Index"
> - Wait for the letter "Index generation has been finished"
>
> **This procedure doesn`t affect your previous investigations.**


## Migration with Docker
Make sure that you have made a backup of your current version

1. Use the latest docker-compose.yml file (the latest version 5.4):
```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/master/docker-compose.yml
```

2. Update ReportPortal using the following command:
```bash
docker-compose -p reportportal up -d --force-recreate
```


## Migration with Kubernetes

1. Compare the latest (5.4) version in the official [Reportportal repository](https://github.com/reportportal/kubernetes/blob/master/reportportal/values.yaml) with the `tag` values for each service. Also you can update your [Chart.yaml](https://github.com/reportportal/kubernetes/blob/master/reportportal/Chart.yaml)
2. Package Helm Chart 
```bash
helm package reportportal
```
3. Upgrade your environment with new versions

```bash
helm upgrade reportportal --set postgresql.endpoint.password=<postgresql_dbuser_password>,rabbitmq.SecretName=<rabbitmq_chart_name> reportportal-5.4.0.tgz
```

#### IMPORTANT
You MUST wait until migration will be finished, doesn't ignore failures of migration, it can be cause of unexpected behaviour!

#### IMPORTANT  

Before you start updating your application, please check release notes at the [reportportal wiki](https://github.com/reportportal/reportportal/wiki)!  
Sometimes, ReportPortal update may require recreation/cleaning of its dependencies (e.g. RabbitMQ), or any other additional actions. 