## Preparing and setting up the environment

Optimal Performance Hardware setup is described below.

### 1.  Disk I/O 

To speed up PostgreSQL database performance, on instance strongly recommended use **SSD disk** hardware.

### 2. CPU utilization 

Consider choosing the **CPU optimized** instances to reduce high CPU utilization of the ReportPortal service-API and speed up ReportPortal overall. 
   
For example:

  * **Azure**: Fsv2-series instances,
  * **AWS**: c5 instances.  

The instance capacity(4 CPUs/8Gb RAM or 8 CPUs/16Gb RAM etc.) should be selected regarding average reporting test-cases/day and average CPU/RAM utilization. If the CPU/RAM utilization of the ReportPortal instance up to 100% a long time daily, consider scale up the VM x2.

System hardware requirements can be found [here](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup#2-cpu-utilization).

### 3. Configuration testing results and saturation points

What does Saturation and vUser means? How to transform it into test cases? 

Please, visit [this page](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup#3-which-scale-i-need-configuration-testing-results-and-saturation-points) for detailed information.

### 4. The database separately from other services

Consider deploying the database separately from other RP services. It allows increasing throughput of the server and performance of the ReportPortal overall. This can be, for example, AWS RDS PostgreSQL Database or a separate VM only for the PostgreSQL database.

Please, visit [this page](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup#4-the-database-separately-from-other-services) for detailed information.

### 5. PostgreSQL Performance Tuning

Since PostgreSQL Database is used, it needs some set of special configs for the best performance. 

Please, visit [this page](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup#5-postgresql-performance-tuning) for detailed information.

### 6. Application connections pool tuning

By default, ReportPortal has 27 connections on service-api and 27 connections in pool on service-authorization.
In general these values are valid for the small and middle servers. But from the middle+ server type, the connection pool may be increased if it's not enough for your server load.

Please, visit [this page](https://reportportal.io/docs/installation-steps/OptimalPerformanceHardwareSetup#6-application-connections-pool-tuning) for detailed information.

## Deploy ReportPortal with Docker

### 1. ReportPortal for Linux/Mac

ReportPortal can be easily deployed using Docker-Compose.

Please, visit [this page](https://reportportal.io/docs/installation-steps/DeployWithDockerOnLinuxMac) for detailed information.

### 2. ReportPortal for Windows

Please, visit [this page](https://reportportal.io/docs/installation-steps/DeployWithDockerOnWindows) for detailed information.

## Deploy ReportPortal with Kubernetes

We use Helm package manager charts to bootstrap a ReportPortal deployment on a Kubernetes cluster.

Please, visit [this page](https://github.com/reportportal/kubernetes) for detailed information.