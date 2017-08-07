3.1 release introduces some Golang-based services instead of Java-based ones in order to improve memory consumption and application bootstrap time.


**Notable changes:**

* Registry's image is replaced. Netflix's Eureka is gone in favor of Consul. 
* Gateway's image is replaced. Instead of `reportportal/service-gateway` which was based on Netflix Zuul we use [fabio](https://github.com/fabiolb/fabio) - golang-based reverse proxy/load balancer
* `service-index` - new service is introduced. Previous gateway was not only proxy/loadbalancer, basically it was springboot-based application and had some business logic e.g. handling 404 errors, health check aggregation, etc. Since we have migrated to another load balancer, this logic was re-implemented with GO and released as `service-index` service

## **Upgrade procedure.**
### **Data volumes upgrade.**
After number of issues on Github and discussions in slack, we realized that clients use example of docker-compose file AS IS. This is pretty fine except the way example's file handles docker volumes. 

```yml
volumes:
  reportportal-data:
```
Such construction asks docker to create new volume for ReportPortal, but does not explicitly mount it to the filesystem. Because of that, clients does not have control over files being created by ReportPortal. **In this release, we suggest to start using explicit mappings to filesystem**. If you map volumes explicitly and do not use auto-generated `reportportal-data` volume, feel free to just create backup and skip the rest of this session. 

1. Create backup of database.
```sh
mongodump --db reportportal --username {username} --password {password} --out ./rp_dump/ >> ./backup.log
```
If you have no mongodump command installed, you can create temporary container to execute command:
```sh
docker run --rm -v $(pwd):/backup  --network reportportal_default mongo bash -c ' mongodump --db reportportal --host mongodb  --out /backup/rp_dump/'
```
Please, pay attention that in the example above the following assumptions were made:
* Your docker-compose project's name is `reportportal`. This is why network has name `reportportal_default`. In general case docker project name is name of the directory where compose file is located. 
* Your database name is `reportportal`
* Authentication on database is disabled. Otherwise, provide username and password.

2. Stop ReportPortal
```sh
docker-compose -p reportportal stop
```
3. Create directory for your data files
Let's place files in current directory. 
```sh
mkdir create data
```
4. Copy Mongo Database files in order to migrate volume
```sh
docker cp reportportal_mongodb_1:/data/db ./data/db
```

Now, you all set! Let's proceed with containers upgrade. 

### **Containers upgrade.**
**Attention. New version of docker-compose file configures containers to store persistent data in current directory (directory docker-compose command is being executed from). Please, make sure you have read and understood previous section.**

1. Remove old containers
```sh
docker-compose -p reportportal rm
```

2. Remove old volume
```sh
docker volume rm reportportal_reportportal-data
```

3. Rename old docker-compose file
```sh
mv docker-compose.yml docker-compose.yml.old
```

4. Download latest docker-compose file
```sh
wget https://raw.githubusercontent.com/reportportal/reportportal/3.1-prepare/docker-compose.yml
```
5. Start new version of ReportPortal
```sh
docker-compose -p reportportal up -d
```


### Bug Tracking Integrations

Bug Tracking Systems integrations (`service-jira`, `service-rally`) disabled by default. 

If you need particular integration, just uncomment corresponding lines at the end of compose file.
```yml
#  jira:
#    image: reportportal/service-jira:3.1.0
#    environment:
#      - RP_PROFILES=docker
#    restart: always

#  rally:
#    image: reportportal/service-rally:3.1.0
#    environment:
#      - RP_PROFILES=docker
#    restart: always
```