# Migration from v5 to v23.1.1

## Migrating a Docker-based Environment 

1. Backup Storage (default local path: `./data/storage`) and Database (default local path: `./data/postgres`).
2. Download the Docker Compose (v3.8) release file with the following command:
```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/v23.1.1/docker-compose.yml
```
2. Adjust the environment variables to fit your preferences.
3. To upgrade ReportPortal to the latest version, please execute the following command:
```bash
docker compose -p reportportal up -d --force-recreate
```

> ⚠️ If you want to switch from MinIO binary storage to Amazon S3, follow this migration [guide](https://github.com/reportportal/migrations-complex/tree/master).


## Migrating a Kubernetes-based Environment

1. Backup Storage and Database.
2. Please be sure to take note of the updated storage values [here](https://github.com/reportportal/kubernetes/blob/develop/reportportal/values.yaml#L441). Adjust the `minio` block to `storage` according to your preferences. For example:

|`minio` values before v23.1.1 mino|`storage` values after v23.1.1|
|---|---|
|`minio:`<br>`  enabled: true`<br>`  type: minio`<br>`  secretName: "storage-password"`<br>`  installdep:`<br>`    enable: false`<br>`  endpoint: http://minio.rp.svc.cluster.local:9000`<br>`  endpointshort: minio.rp.svc.cluster.local:9000`<br>`  region: ""`<br>`  accesskey: ""`<br>`  secretkey: ""`<br>`  accesskeyName: "access-key"`<br>`  secretkeyName: "secret-key"`<br>`  bucketPrefix: ""`<br>`  defaultBucketName: ""`<br>`  integrationSaltPath: ""`|<br>`storage:`<br>`  type: minio`<br>`  installdep:`<br>`    enable: false`<br>`  secretName: "storage-password"`<br>`  accesskeyName: "access-key"`<br>`  secretkeyName: "secret-key"`<br>`  accesskey: ""`<br>`  secretkey: ""`<br>`  endpoint: http://minio.rp.svc.cluster.local:9000`<br>`  endpointshort: minio.rp.svc.cluster.local:9000`<br>`  region: ""`<br>`  bucket:`<br>`    type: multi`<br>`    bucketDefaultName: "rp-bucket"`<br>`    bucketMultiPrefix: "prj-"`<br>`    bucketMultiPostfix: ""`<br>`    bucketMultiSaltName: "keystore"`|
3. Add the ReportPortal Helm Chart repository:
```bash
helm repo add reportportal https://reportportal.io/kubernetes && helm repo update reportportal
```
3. Upgrade your chart:
```bash
helm upgrade my-release -f my-values.yaml reportportal/reportportal --wait
```
> ⚠️ If you want to switch from MinIO binary storage to Amazon S3, follow migration guide: [link #1](https://github.com/reportportal/migrations-complex/tree/master), [link #2](> ⚠️ If you want to switch from MinIO binary storage to Amazon S3, follow this [guide](https://github.com/reportportal/migrations-complex/tree/master/charts).