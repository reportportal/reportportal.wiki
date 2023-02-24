# Migration from version 5.x to 5.7.4

## Table of Contents
1. [ReportPortal moves test logs from PostgreSQL to Elastic-type engines](#ReportPortal-moves-test-logs-from-PostgreSQL-to-Elastic-type-engines)
2. [Migration with Docker](#Migration-with-Docker)
3. [Migration with Kubernetes](#Migration-with-Kubernetes)

## ReportPortal moves test logs from PostgreSQL to Elastic-type engines

Since version `5.7.4` ReportPortal allows double entry by default. To disable double entry, you need to:

### 🐳 Docker

Remove environment variables from [docker-compose.yaml](https://github.com/reportportal/reportportal/blob/5.7.4/docker-compose.yml):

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

### 🧊 Kubernetes

Disable double entry in [values.yaml](https://github.com/reportportal/kubernetes/blob/reportportal-5.7.4/reportportal/values.yaml#L404) with `false` flag 

```yaml
elasticsearch:
  doubleEntry:
    enable: false
```

### Reference: 
1. [Double entry](https://reportportal.io/blog/double-entry-in-5.7.2) | ReportPortal blog
2. [Elasticsearch Performance Tuning](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup/#7-elasticsearch-performance-tuning) | ReportPortal documetation


## 🐳 Migration with Docker 
> ❗ Make sure you have backed up your current ReportPortal environment.

1. Use the latest `docker-compose.yml` file:

```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/5.7.4/docker-compose.yml
```

2. Update ReportPortal using the following command:

```bash
docker-compose -p reportportal up -d --force-recreate
```


## 🧊 Migration with Kubernetes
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