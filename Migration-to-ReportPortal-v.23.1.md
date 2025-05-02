# Migration from version 5.x to 23.1 (ex.5.7.5)

## Migration with Docker 
> ❗ Make sure you have backed up your current ReportPortal environment.

1. Use the latest `docker-compose.yml` file:

```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/refs/tags/23.1/docker-compose.yml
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
2. Compare your values with the latest version in the [repository](https://github.com/reportportal/kubernetes/blob/reportportal-5.8.0/reportportal/values.yaml).

3. Upgrade your chart:

```bash
helm upgrade \
  my-release \
  -f values.yaml \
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
helm upgrade my-reportportal -f my-values.yaml reportportal-5.8.0.tgz
```

5. If you `doubleEntry.enable: true` you need to regenerate the ElasticSearch indexes. [How to generate ElasticSearch index](https://reportportal.io/docs/analysis/AutoAnalysisOfLaunches/#removegenerate-elasticsearch-index)