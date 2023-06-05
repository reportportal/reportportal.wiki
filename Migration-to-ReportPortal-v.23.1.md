# Migration from version 5.x to 23.1 (ex.5.7.5)

❗ **Since version `5.7.4` ReportPortal allows double entry by default**

## Table of Contents
* [Double Entry](#Double-Entry)
  * [Docker updates](#Docker-updates)
  * [Kubernetes updates](#Kubernetes-updates)
  * [References](#References)
* [Migration with Docker](#Migration-with-Docker)
* [Migration with Kubernetes](#Migration-with-Kubernetes)

## Double Entry

ReportPortal moves test logs from PostgreSQL to Elastic-type engines. [More info...](https://reportportal.io/blog/double-entry-in-5.7.2) 


### Docker updates

For Docker, you need to increase the amount of storage for ElasticSearch. Also, you have to set up simple docker monitoring for a better understanding of your resource utilization. Possibly you need to increase the resources of the docker host.

To disable double entry, you need to remove environment variables from [docker-compose.yaml](https://github.com/reportportal/reportportal/blob/5.7.4/docker-compose.yml):

```yaml
version: '2.4'
services:
  api:
    environment:
      RP_ELASTICSEARCHLOGMESSAGE_HOST: true

  jobs:
    environment:
      RP_ELASTICSEARCH_HOST: http://elasticsearch:9200
      RP_ELASTICSEARCH_USERNAME: elastic
      RP_ELASTICSEARCH_PASSWORD:  elastic1q2w3e
```

### Kubernetes updates

For better performance in Kubernetes, we recommend deploying ElasticSearch as a 3-node solution with `2 CPUs` and `4Gb Mem` per node.

To disable double entry, you need to switch `elasticsearch.doubleEntry.enable` in [values.yaml](https://github.com/reportportal/kubernetes/blob/reportportal-5.7.4/reportportal/values.yaml#L404) with `false` flag 

```yaml
elasticsearch:
  doubleEntry:
    enable: false
```

### References
1. [Double entry](https://reportportal.io/blog/double-entry-in-5.7.2) | ReportPortal blog
2. [Elasticsearch Performance Tuning](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup/#7-elasticsearch-performance-tuning) | ReportPortal documetation


## Migration with Docker 
> ❗ Make sure you have backed up your current ReportPortal environment.

1. Use the latest `docker-compose.yml` file:

```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/5.7.4/docker-compose.yml
```

2. Update ReportPortal using the following command:

```bash
docker-compose -p reportportal up -d --force-recreate
```

3. If you use the double entry you need to regenerate the ElasticSearch indexes. [How to generate ElasticSearch index](https://reportportal.io/docs/analysis/AutoAnalysisOfLaunches/#removegenerate-elasticsearch-index)

## Migration with Kubernetes
> ❗ Make sure you have backed up your current ReportPortal environment.

### Using Rport Portal Helm repository

1. Add the ReportPortal Helm charts repository:

```bash
helm repo add reportportal https://reportportal.github.io/kubernetes
helm repo update
```
2. Compare your values with the latest version in the [repository](https://github.com/reportportal/kubernetes/blob/reportportal-5.7.4/reportportal/values.yaml).

3. Upgrade your chart:

```bash
helm upgrade \
  my-reportportal \
  -f my-values.yaml \
  reportportal/reportportal
```

4. If you `doubleEntry.enable: true` you need to regenerate the ElasticSearch indexes. [How to generate ElasticSearch index](https://reportportal.io/docs/analysis/AutoAnalysisOfLaunches/#removegenerate-elasticsearch-index)


### Using manual update
1. Download the GitHub repository:

```bash
git clone https://github.com/reportportal/kubernetes.git
mv ./kubernetes/reportportal ./reportportal
rm -rf ./kubernetes
```

2. Compare your values with the latest from ./reportportal.

3. Build dependencies:

```bash
helm dependency build
```

3. Package a chart directory into a chart archive:

```bash
helm package ./reportportal
```

4. Upgrade your chart:

```bash
helm upgrade my-reportportal -f my-values.yaml reportportal-5.7.4.tgz
```

5. If you `doubleEntry.enable: true` you need to regenerate the ElasticSearch indexes. [How to generate ElasticSearch index](https://reportportal.io/docs/analysis/AutoAnalysisOfLaunches/#removegenerate-elasticsearch-index)