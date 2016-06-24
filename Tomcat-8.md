**Get Tomcat 8!**

* Download it from [here](http://tomcat.apache.org/download-80.cgi)

**Set the default user Tomcat**

* One downloaded, open the configuration file _tomcat-users.xml._ Uncomment this lines:

`<role rolename="tomcat"/>
<user username="tomcat" password="<must-be-changed>" roles="tomcat"/>`

* Next, set the rolename to "manager-script" and the password for "tomcat"

`<role rolename="manager-script"/>
<user username="tomcat" password="tomcat" roles="manager-script"/>`

**Configuration on NetBeans**

* Go to **tools > Server** and click on **Add Server...**

* Choose **Apache Tomcat or TomEE**

* Set the Tomca 8 folder (the one downloaded in previous steps)

* Set user **tomcat** and password **tomcat**. And Finish! 