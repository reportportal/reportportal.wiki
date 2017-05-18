Recognize docker's project name of ReportPortal, by exporting it into variable `RP_DOCKER_PROJECT`:
```bash
export RP_DOCKER_PROJECT=$(docker volume ls | grep reportportal-data | awk '{print $2}' | sed 's/\(.*\)_reportportal-data/\1/')
```
Docker's project name is basically the **prefix** of your containers. To figure out it manually, you can execute
```bash
docker ps --format="table {{.Names}}"
```
For example, for the following output project name would be **'reportportal'**
```
NAMES
reportportal_ui_1
reportportal_api_1
reportportal_mongodb_1
reportportal_redis_1
reportportal_registry_1
reportportal_gateway_1
reportportal_uat_1
reportportal_jira_1
reportportal_rally_1
```

Check the name in variable by executing:
```bash
echo ${RP_DOCKER_PROJECT}
```
This should output single name of project.

If you have few names in it, you should clean unused projects. Mostly it happens if you try to start RP with different compose files.
You can clean it with `docker system prune` command. **BUT it will remove all unused images**, so keep aware of it if you have other docker projects running. 


### Major releases:
1. Backup your data: copy directory mounted to reportportal-data volume (or mongodb data directory in case of some custom location). It will help you to get everything back, in case of update went wrong.

To find actual path of volume, execute:
```bash
docker volume inspect "${RP_DOCKER_PROJECT}_reportportal-data" | grep "Mountpoint"
```
2. Open folder, where your store `docker-compose.yml`. Stop and remove existing containers by
```bash
docker-compose -p "${RP_DOCKER_PROJECT}" rm -f
```
if you miss/delete `docker-compose.yml`, then you can stop and delete it with:
```bash
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```
3. Download the latest version of docker-compose file. 
```bash
wget https://github.com/reportportal/reportportal/releases/download/{VERSION}/docker-compose.yml
```
4. Start new containers
```bash
docker-compose -p "${RP_DOCKER_PROJECT}" up -d
```
to re-create/update all containers. During bootstrap, API service updates database to the latest version automatically.


### Minor releases:

It's allowed to use zero-downtime update scheme if no db changes are required.
Usually, such approach applicable for minor releases. 

For example, we need to update ui service only. Set of steps would be the following:

1. Update docker compose with the latest version
2. ```docker-compose scale ui=2``` to create one more instance with latest version, which will be named as 'reportportal_ui_2' ({projectname_containername_number })
Wait until netstat shows there are active connections to the just created instance.
```bash
docker exec "${RP_DOCKER_PROJECT}_ui_1" netstat
```
2. Remove old container named "${RP_DOCKER_PROJECT}_ui_1"
```bash
docker rm -f "${RP_DOCKER_PROJECT}_ui_1"
```
3. (Optional) You can also rename "${RP_DOCKER_PROJECT}_ui_2" to "${RP_DOCKER_PROJECT}_ui_1" to make everything clean and tidy 