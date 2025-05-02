# Migration from v5 to v23.2

## Migrating a Docker-based Environment 

1. Backup Storage (default local path: `./data/storage`) and Database (default local path: `./data/postgres`).
2. Download the Docker Compose (v3.8) release file with the following command:
```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/23.2/docker-compose.yml
```
2. ⚠️ **Take note of the adjusted Docker volumes settings for [elasticsearch](https://github.com/reportportal/reportportal/blob/v23.2/docker-compose.yml#L344), [postgres](https://github.com/reportportal/reportportal/blob/v23.2/docker-compose.yml#L402), and [minio](https://github.com/reportportal/reportportal/blob/v23.2/docker-compose.yml#L375)**. Please customize the environment variables to suit your preferences.
3. To upgrade ReportPortal to the latest version, please execute the following command:
```bash
docker compose -p reportportal up -d --force-recreate
```

> ⚠️ If you want to switch from MinIO binary storage to Amazon S3, follow this migration [guide](https://github.com/reportportal/migrations-complex/tree/master).


## Migrating a Kubernetes-based Environment

1. Backup Storage and Database.
2. Please be sure to keep in mind the updated storage values [here](https://github.com/reportportal/kubernetes/blob/reportportal-5.10.0/reportportal/values.yaml#L449). Adjust the `minio` block to `storage` according to your preferences. For example:

|`minio` values before v23.1.1 mino|`storage` values after v23.1.1|
|---|---|
|`minio:`<br>`  enabled: true`<br>`  type: minio`<br>`  secretName: "storage-password"`<br>`  installdep:`<br>`    enable: false`<br>`  endpoint: http://minio.rp.svc.cluster.local:9000`<br>`  endpointshort: minio.rp.svc.cluster.local:9000`<br>`  region: ""`<br>`  accesskey: ""`<br>`  secretkey: ""`<br>`  accesskeyName: "access-key"`<br>`  secretkeyName: "secret-key"`<br>`  bucketPrefix: ""`<br>`  defaultBucketName: ""`<br>`  integrationSaltPath: ""`|<br>`storage:`<br>`  type: minio`<br>`  installdep:`<br>`    enable: false`<br>`  secretName: "storage-password"`<br>`  accesskeyName: "access-key"`<br>`  secretkeyName: "secret-key"`<br>`  accesskey: ""`<br>`  secretkey: ""`<br>`  endpoint: http://minio.rp.svc.cluster.local:9000`<br>`  endpointshort: minio.rp.svc.cluster.local:9000`<br>`  region: ""`<br>`  bucket:`<br>`    type: multi`<br>`    bucketDefaultName: "rp-bucket"`<br>`    bucketMultiPrefix: "prj-"`<br>`    bucketMultiPostfix: ""`<br>`    bucketMultiSaltName: "keystore"`|


| Name | Description | Values |
| --- | --- | --- |
| `storage.type`| Switch between two storage types: `minio` and `s3` | `minio` |
| `storage.installdep.enable` | Install MinIO as dependency | false |
| `storage.secretName` | Name of existing Secret containing `access-key` and `secret-key` | `""`|
| `storage.accesskeyName` | env[].valueFrom.secretKeyRef.key for MinIO secret | `access-key` |
| `storage.secretkeyName` | env[].valueFrom.secretKeyRef.key for MinIO secret | `secret-key` |
| `storage.accesskey` | Access key if the secret has not been set | `""` |
| `storage.secretkey` | Secret key if the secret has not been set | `""` |
|`storage.endpoint`|MinIO host|`http://<minio-release-name>-minio.default.svc.cluster.local:9000`|
|`storage.endpoint`|MinIO host without protocol |`<minio-release-name>-minio.default.svc.cluster.local:9000`|
|`storage.region`|Region for S3 bucket|`""`|
|`storage.bucket.type`|Switch between ReportPortal storage types. Migration is required if you are using a version of ReportPortal other than `23.1.1`. [Link #1](https://github.com/reportportal/migrations-complex/tree/master), [link #2](https://github.com/reportportal/migrations-complex/tree/master/charts), [link #3](https://reportportal.io/migrations-complex/) |`multi`|
|`storage.bucket.bucketDefaultName`| When `bucket.type=multi` `bucketDefaultName` defines plugins bucket, when `bucket.type=single` `bucketDefaultName` defines default single bucket name |`rp-bucket`|
|`storage.bucket.bucketMultiPrefix`|Prefix for buckets only for all multi-buckets|`prj-`|
|`storage.bucket.bucketMultiPostfix`|Postfix for buckets only for all multi-buckets|`""`|
|`storage.bucket.bucketMultiSaltName`|Integration Salt bucket name only for multi-bucket. Storing Auth secrets|`""`|

> ReportPortal uses [JCloud](https://jclouds.apache.org/guides/aws/) data storage.


3. Add the ReportPortal Helm Chart repository:
```bash
helm repo add reportportal https://reportportal.io/kubernetes && helm repo update reportportal
```
4. Upgrade your chart:
```bash
helm upgrade my-release -f my-values.yaml reportportal/reportportal --wait
```
> ⚠️ If you want to switch from MinIO binary storage to Amazon S3, follow migration guide: [link #1](https://github.com/reportportal/migrations-complex/tree/master), [link #2](https://github.com/reportportal/migrations-complex/tree/master/charts), [link #3](https://reportportal.io/migrations-complex/)

## Open Search Support 
> ⚠️ The upcoming releases will incorporate complete backing for Open Search.

To set up Open Search instead of Elastic Search, refer to the following installation [guide](https://github.com/reportportal/migrations#enabling-opensearch-support)

- For **Kubernetes** include `OS_HOST`, `OS_PORT `, `OS_PROTOCOL` envs to [Migrations environments template](https://github.com/reportportal/kubernetes/blob/reportportal-5.10.0/reportportal/templates/migrations-job.yaml#L28). Also, ensure that you complete the values in the Elastic Search section found at this [link](https://github.com/reportportal/kubernetes/blob/reportportal-5.10.0/reportportal/values.yaml#L433)

- For **Docker** also include `OS_HOST`, `OS_PORT `, `OS_PROTOCOL` envs to [Migrations environments docker-compose file]( https://github.com/reportportal/reportportal/blob/v23.2/docker-compose.yml#L104).


Additional information about Open Search support can be find at [this guide](https://github.com/reportportal/migrations#enabling-opensearch-support). 

