# Migration from versions 4.0+ - to 5.1

For such kind of migration, it is required firstly to migrate from version 4.0 to version 5.0. And after that, you can perform a migration from version 5.0 to version 5.1.
Details https://github.com/reportportal/reportportal/wiki/Migration-to-ReportPortal-v.5

# Migration from versions 5.0 - to 5.1

>*Important:* We are constantly improving ReportPortal. And in version 5.1 we have changed a way we encrypt your        
> personal data. Please be aware, that for successful interaction with version 5.1 you need to change a password at the   
> first login.
> - Click on 'Forgot password' on the Login page
> - Fill and submit the form
> - Login ReportPortal with a new password

## Migration with Docker
>**Note:**  Starting with this version we are using  Traefik 2.0 

**0.** Make sure that you have made a [backup of your current version](https://reportportal.io/docs/Deploy-with-Docker%3Eupdating-reportportal-with-docker).

**1.** Update services  versions in your existing docker-compose.yml file (the latest version 5.1):

>**Note:** use your existing docker-compose.yml file, compare it with the [new one](https://github.com/reportportal/reportportal/blob/master/docker-compose.yml) and make necessary changes.

**2.** Update ReportPortal using the following command:
`docker-compose -p reportportal up -d --force-recreate`


## Migration with Kuber


