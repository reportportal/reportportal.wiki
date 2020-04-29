# Migration from versions 4.х to 5.1

For such kind of migration, it is required firstly to migrate from version 4.0 to version 5.0. And after that, you can perform a migration from version 5.0 to version 5.1.
Details https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5


# Migration from version 5.0 to 5.1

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
>**Important 2:** In version 5.1 we present an improved ML Analyzer. Before using it you need to regenerate the index in Elastic Search. For that, Admin or Project Manager should:
> - Open project in ReportPortal
> - Open Auto-Analysis Settings 
> - Click on the button "Generate Index"
> - Wait for the letter "Index generation has been finished"
>
> **This procedure doesn`t affect your previous investigations.**

***
>**Important 3:**
If you faced issue with Patter analysis in version 5.1, please explore the GitHub issue:
https://github.com/reportportal/reportportal/issues/937
>
## Migration with Docker
**0.** Make sure that you have made a [backup of your current version](https://reportportal.io/docs/Deploy-with-Docker%3Eupdating-reportportal-with-docker).

**1.** Update services  versions in your existing docker-compose.yml file (the latest version 5.1):

>**Note:** use your existing docker-compose.yml file, compare it with the [new one](https://github.com/reportportal/reportportal/blob/master/docker-compose.yml) and make necessary changes.

**2.** Update ReportPortal using the following command:
`docker-compose -p reportportal up -d --force-recreate`

> Important 3:*


## Migration with Kubernetes

We have improved some chart's templates in addition to updating the values.yaml. Therefore successful update from 5.0.0 to 5.1.0 requires ReportPortal Helm chart re-deploy.

In order to save your data, please do not delete the following components of your installation
- MinIO
- Elasticsearch
- PostgreSQL
- RabbitMQ

Steps to update ReportPortal from 5.0.0 to 5.1.0
- Delete the current ReportPortal helm chart installation
- Download the latest [version](https://github.com/reportportal/kubernetes/tree/master/reportportal/v5) to your workstation
- Update corresponding sections of values.yaml with your personal values (PostgreSQL, Elasticsearch, MinIO, RabbitMQ + Ingress domain name and host if used) completely similar to your previous values.yaml version
- Deploy new ReportPortal helm chart


