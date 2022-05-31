Migration from versions 4.3 to 5.6

Migration from version 5.0 (5.1, 5.2, 5.3, 5.4, 5.5) to 5.7.1

# Migration from version 5.6 to 5.7.1

**Important:** In version 5.7 Jira Cloud and Azure DevOps plugin were implemented for posting new bugs.
You can download plugins via the links:

* [Jira Cloud](https://github.com/reportportal/plugin-bts-jira-cloud/packages/1366483)

* [Azure DevOps](https://github.com/reportportal/plugin-bts-azure/packages/1366495)


**This procedure doesn`t affect your previous investigations.**

## Migration with Docker 🐳

❗ Make sure that you have made a backup of your current ReportPortal environment.

1. Use the latest docker-compose.yml file (the latest version 5.7.1):

```bash
curl -LO  https://raw.githubusercontent.com/reportportal/reportportal/5.7.1/docker-compose.yml
```

2. Update ReportPortal using the following command:

```bash
docker-compose -p reportportal up -d --force-recreate
```

## Migration with Kubernetes 🧊

❗ Make sure that you have made a backup of your current ReportPortal environment.

### RportPortal Helm repository

1. Add the ReportPortal Helm charts repository:

```bash 
helm repo add reportportal https://reportportal.github.io/kubernetes && helm repo update
```

2. Compare your values with the repository.

3. Update the current version:

```bash
helm upgrade my-reportportal -f my-values.yaml reportportal/reportportal
```

### Manualy update

1. Download the GitHub repository:

```bash
git clone https://github.com/reportportal/kubernetes.git && \
mv ./kubernetes/reportportal ./reportportal && rm -rf ./kubernetes
```

2. Compare your values with the repository.

3. Package a chart directory into a chart archive:

```bash
helm package ./reportportal
```

4. Update the current version

```bash
helm upgrade my-reportportal -f my-values.yaml reportportal-5.7.1.tgz
```