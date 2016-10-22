- [Production readiness](https://github.com/reportportal/reportportal/blob/master/installation.md#production-readiness)
- [Production set](https://github.com/reportportal/reportportal/wiki/Production-Ready-set-and-Deployment-Customization#production-set)
- [System requirements](https://github.com/reportportal/reportportal/blob/master/installation.md#system-requirements)
- [Linux server  tuning](https://github.com/reportportal/reportportal/blob/master/installation.md#linux-server-tuning)


### Production readiness

You can use the Report Portal appliances (Docker) for small production setups but please consider to harden the security of the box before.

- Set another password for the default ubuntu/linux user
- Disable remote password logins in /etc/ssh/sshd_config and deploy proper ssh keys
- Separate the box network-wise from the outside
- add additional RAM to the appliance and raise the java heap!
- add additional HDD to the appliance and extend disk space. Mount external disk space.
- add the appliance to your monitoring and metric systems.

If you want to create your own customized setup take a look at our [other installation methods]().

### Production set configuration

//TODO
* description
* image
* steps with compose links

### Prerequisites 

The ReportPortal server application has the following prerequisites:

- Some modern Linux distribution (Debian Linux, Ubuntu Linux, or CentOS recommended)
- [Docker](http://docs-stage.docker.com/engine/installation/) 
- [MongoDB 3.0.+ or later](https://docs.mongodb.com/manual/administration/install-community/) (latest stable version is recommended)

### System requirements

#### Small Team or Demo set 
Here only 1 VM can be used. Both application and database deployed at VM.

 | Minimal | Recommended
--- | ------ | ---
vCPU | 1    | 2
RAM  | 2Gb   | 8Gb
AWS shape mapping | m1.small| m1.large
*Storage  | 5GB+   | 40Gb+

> Storage volume in a straight line depends on the number of logs and binary objects you log in. For example, screenshots take most of this volume

#### Production
Here you should use 2 VMs: first for application, second for database.

Rather than storing documents on-disk, MongoDB retains them in-memory for more predictable data latencies. And released memory by application containers will be fully used by Mongo engine. 

 | Application VM | Database VM
---- | ------ | ----
virtual CPU | 8    | 8
RAM  | 16Gb   | 16Gb
AWS shape mapping | m1.xlarge | m1.xlarge
*Storage  | 10GB+   | 100Gb+ 

> This set successfully serves 100 projects 100 active users

> Storage volume in a straight line depends on the number of logs and binary objects you log in. For example, screenshots take most of this volume

### Linux server tuning
>mostly related to server with MongoDB

If you are going to use ReportPortal by a lot of users, probably, you need to increase limits for open files \ file descriptors under Linux OS. Following example will show how to increase this limit under CentOS:

There is possibility to setup limits for specified user and\or group. So...

1.  Open limits.conf file

2.  ``` [root@server /]# vi /etc/security/limits.conf  ```

3.  Add specified limits, for example following will setup limits in 65535 open `files\file` descriptors:
  ```Shell
  #<domain> <type> <item> <value>
  * soft nproc 65535
  * hard nproc 65535
  ```


4.  Or for specified user:
  ```Shell
   #<domain> <type> <item> <value> 
   httpd soft nproc 65535 
   httpd hard nproc 65535
  ```