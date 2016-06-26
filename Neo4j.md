**Download Neo4j**

* Get download from [here](https://neo4j.com/)

**Configure Neo4j**

* Just unzip the compress file

* Edit the following configuration file **neo4j-community-XX/conf/neo4j-server.properties**, and set **dbms.security.auth_enabled** to false

**Set a database**

* Edit the file **neo4j-community-XX/conf/neo4j-server.properties**. Gives the path of the rdf.db folder to the variable **org.neo4j.server.database.location**

**Run Neo4j**

* go to **neo4j-community-XX/bin** and execute

`./neo4j start`

* Test if neo4j is up **http://localhost:7474**
