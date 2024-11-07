1. Review changes in `docker-compose.yml` by comparing GitHub release tags: [v24.1...v24.2](https://github.com/reportportal/reportportal/compare/v24.1...v24.2)
> ☝️ Please note that the double-entry environments have been removed from version 24.2.0

> ☝️ Postgres 16 has been upgraded in the [master branch](https://github.com/reportportal/reportportal/blob/master/docker-compose.yml) and will be included in a future release. Please read about the migration process from Postgres v12 to v16: [Upgrading PostgreSQL](https://github.com/reportportal/reportportal/wiki/Upgrading-PostgreSQL-for-ReportPortal-v24.2-and-later)
2. Change your own `docker-compose.yml` regarding new environments and image versions. Important release v24.2 changes:
   - Service API has the new [AMQP settings](https://github.com/reportportal/reportportal/blob/v24.2/docker-compose.yml#L215-L217).
   - RabbitMQ now requires additional [plugins](https://github.com/reportportal/reportportal/blob/v24.2/docker-compose.yml#L101) to ensure proper functionality of ReportPortal.
   - If you're using your own RabbitMQ instance, please upgrade your RabbitMQ Helm chart or instance to install the necessary plugins. Note that RabbitMQ **v3.12+** is required for the shovel plugin. Required Plugins:
     - [rabbitmq_shovel](https://www.rabbitmq.com/shovel.html)
     - [rabbitmq_shovel_management](https://www.rabbitmq.com/docs/shovel#status)
     - [rabbitmq_consistent_hash_exchange](https://github.com/rabbitmq/rabbitmq-server/blob/main/deps/rabbitmq_consistent_hash_exchange/README.md)
   - All the ReportPortal services changed images to new versions. Check the latest from the [dockerhub](https://hub.docker.com/u/reportportal). 
4. Upgrade ReportPortal using the following command:
   ```bash
   docker compose -p reportportal up -d --force-recreate
   ```