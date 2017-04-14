Recognize docker's project name of ReportPortal:
```bash
export RP_DOCKER_PROJECT=$(docker volume ls | grep reportportal-data | awk '{print $2}' | sed 's/\(.*\)_reportportal-data/\1/')
```


### Major releases:
1. Backup your data: copy directory mounted to reportportal-data volume (or mongodb data directory in case of some custom location). To find actual path of volume, execute:
```bash
docker volume inspect "${RP_DOCKER_PROJECT}_reportportal-data" | grep "Mountpoint"
```
2. Stop and remove existing containers 
```bash
docker-compose -p "${RP_DOCKER_PROJECT}" rm -f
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

