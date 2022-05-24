Migration from versions 4.3 to 5.6

Migration from version 5.0 (5.1, 5.2, 5.3, 5.4, 5.5) to 5.6.2

# Migration from version 5.5 to 5.6

* **Important:** In version 5.6 we have added improvements for ML Analyzer. Before using it please regenerate the index in Elastic Search. For that, Admin or Project Manager should:

* Open project in ReportPortal
* Open Auto-Analysis Settings
* Click on the button "Generate Index"
* Wait for the letter "Index generation has been finished"

**This procedure doesn`t affect your previous investigations.**

## Migration with Docker

Make sure that you have made a backup of your current version

1. Use the latest docker-compose.yml file (the latest version 5.6):

`curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/5.6.0/docker-compose.yml`

2. Update ReportPortal using the following command:

`docker-compose -p reportportal up -d --force-recreate`

## Migration with Kubernetes

1. Compare the latest (5.6) version in the official [Reportportal repository](https://github.com/reportportal/kubernetes/blob/5.6.0/reportportal/values.yaml) with the tag values for each service. Also you can update your [Chart.yaml](https://github.com/reportportal/kubernetes/blob/5.6.0/reportportal/Chart.yaml)

2. Package Helm Chart

`helm package reportportal`

3. Upgrade your environment with new versions

`helm upgrade reportportal --set postgresql.endpoint.password=<postgresql_dbuser_password>,rabbitmq.SecretName=<rabbitmq_chart_name> reportportal-5.6.0.tgz`

### IMPORTANT

Before you start updating your application, please check release notes at the [reportportal wiki](https://github.com/reportportal/reportportal/wiki)!
Sometimes, ReportPortal update may require recreation/cleaning of its dependencies (e.g. RabbitMQ), or any other additional actions.