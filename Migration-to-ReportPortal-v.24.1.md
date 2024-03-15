> ☝️ Migrations supported from v5.7+
> 
> ☝️ Before starting, ensure to create a [backup of ReportPortal](https://reportportal.io/docs)
>
> ☝️ Kubernetes migration guide moved to [ReportPortal Kubernetes Wiki](https://github.com/reportportal/kubernetes/wiki/Migration-guide)

1. Docker Compose has been updated to version 3.8. You can verify compatibility between Docker Compose and Docker Engine by referring to the official documentation at https://docs.docker.com/compose/compose-file/compose-versioning/.
2. ReportPortal implemented [anchors](https://docs.docker.com/compose/compose-file/10-fragments/) to streamline the utilization of re-usable values.
3. ReportPortal has replaced MinIO with a File system and ElasticSearch with OpenSearch. To migrate successfully from ReportPortal v5.5 to v24.1, follow these steps:
    - Adjust volume paths for the API, UAT, Jobs, Analyzer, and Analyzer Train containers in the Docker Compose file:

    FROM:
    ```yaml
    volumes:
   - storage:/data/storage
    ```
    TO:
    ```yaml
    volumes:
       - ./local_path_to_your_storage:/data/storage
    ```

    - Update the volume path for the PostgreSQL database container:

    FROM:
    ```yaml
    volumes:
       - postgres:/var/lib/postgresql/data
    ```
    TO:
    ```yaml
    volumes:
       - ./local_path_to_your_storage:/var/lib/postgresql/data
    ```

 4. To upgrade ReportPortal to version 24.1, it is necessary to remove orphan containers using the flag `--remove-orphans`:

    ```bash
    docker compose up -d --force-recreate --remove-orphans
    ```

> ElasticSearch migration to OpenSearch isn't required.