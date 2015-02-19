**Prerequisites**
***


1. JDK 7
2. Tomcat 7
3. Postgresql 9.0
4. [WIRA Tar](http://demo.wira.io/wiradownloads/wira.tar)

**Setup**
Assuming JDK, Postgresql, Tomcat7 are successfully installed:

a. Extract WiraBPM.war into your projects folder. 

We will refer to the WiraBPM folder as **$WiraHome** moving forward.

**Create db**

>create database workflowmgr;

**Load Test Data**

Go To **$WiraHome**/data run import.sql against your DB
>psql -U postgres workflowmgr<workflowmgr.dmp

**Configure Tomcat**

Go to **$WiraHome**/tomcat/bin
>Copy setenv.sh to $TOMCAT_HOME/bin

>cp **$WiraHome**/tomcat/bin/setenv.sh $TOMCAT_HOME/bin

Go to **$WiraHome**/tomcat/conf
>Copy btm-config.properties, context.properties, resources.properties, server.xml to $TOMCAT_HOME/conf

>cd **$WiraHome**/tomcat/conf
>cp btm-config.properties context.xml resources.properties server.xml $TOMCAT_HOME/conf

Edit resources.properties to provide you db username & password

Go to **$WiraHome**/tomcat/lib
>Copy the jar files in this folder to $TOMCAT_HOME/lib

>cp **$WiraHome**/tomcat/lib/*.jar $TOMCAT_HOME/lib

Go To **$WiraHome**
>Copy wira.war to $TOMCAT_HOME/webapps
>cp **$WiraHome**/wira.war $TOMCAT_HOME/webapps

Thats it, restart your Tomcat instance and confirm it starts without an error.


Open [http://localhost:8080/wira](http://localhost:8080/wira) and confirm the link works. If this is so, setup is complete!

**Login as:** 

Username     | Password
Administrator | pass 

Lookup other users on this url - (accessible to admin only)
