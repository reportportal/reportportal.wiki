3.1 release introduces some Golang-based services instead of Java-based ones in order to improve memory consumption and application bootstrap time. 

**Notable changes:**

* Registry's image is replaced. Netflix's Eureka has been replaced with Consul. 
* Gateway's image is replaced. Instead reportportal/service-gateway which was based on Netflix Zuul we use fabiolb/fabio - golang-based reverse proxy/load balancer
* service-index - new service is introduced. Previous gateway was basically springboot-based application, it has some logic e.g. handling 404 error, health check aggregation, etc. Since we have migrated to another load balancer, this logic was re-implemented in golang and released as 'service-index' service

## **Upgrade procedure.**
### **Data volumes upgrade.**
After number of issues on Github and discussions in slack, we realized that clients use example of docker-compose file AS IS. This is pretty fine except the way example's file handles docker volumes. 

```yml
volumes:
  reportportal-data:
```
Such construction asks docker to create new volume for ReportPortal, but does not explicitly mount it to the filesystem. Because of that, clients does not have control over files being created by ReportPortal. In this release, we suggest to start using explicit mappings to filesystem. If you map volumes explicitly and do not use auto-generated 'reportportal-data' volume, feel free to just create backup and skip the rest of this session. 

1. Create backup of database. 
```sh
mongodump --db reportportal --username {username} --password {password} --out ./rp_dump/ >> ./backup.log
```
If you have no mongodump command installed, you can create temporary container to execute command:
```sh
docker run --rm -v $(pwd):/backup  --network reportportal_default mongo bash -c ' mongodump --db reportportal --host mongodb  --out /backup/rp_dump/'
```
Please, pay attention that in the example above the following assumptions were made:
1. Your docker-compose project's name is 'reportportal'. This is why network has name 'reportportal_default'. In general case docker project name is name of the directory where compose file is located. 
2. Your database name is 'reportportal'
3. Authentication on database is disabled. Otherwise, provide username and password.

2. 