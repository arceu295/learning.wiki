# APACHE TOMCAT 8

## Admin console
URL: {host_name}**/manager/html**
Configure user: ../tomcat/conf/tomcat-users.xml
```
<role rolename="tomcat" />
<role rolename="manager-gui" />
<user username="tomcat" password="tomcat" roles="manager-gui,tomcat" />
```

## Deployment
The standard deployment format for web applications is a .war file.
Just put application into the _**webapps**_ folder, tomcat will unpack the war and make application available.

### Hot deployment
To deploy a new application, you must restart the server.
Tomcat provides a hot deployment option, which deploys an application without the need to restart.
To enable hot deployment, the _**autoDeploy**_ attribute from host tag in server.xml must be set to true.

## Tomcat as HTTP Server
The standard directory will be webapps/ROOT.

Change the _**listings**_ in the file conf/web.xml from false to true to allow directory browsing.

## Directory layout
* /lib: store libraries to share between all applications
* /conf: store configuration files

***
NOTE