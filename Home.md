Welcome to the jare wiki!

Jare is the Java Rule Engine. A rule engine written in Java to execute business rules against data.

The business rules are orchestrated in the Business Rules Maintenance Tool which is a web application also available here on this github account. It captures the rule logic in projects and a project can be exported and used with the rule engine. The tool uses a mysql/mariadb database to store the information.

For Pentaho Data Integration - the Pentaho ETL tool - two plugins are available to use the rule engine inside the ETL process. One plugin executes the business logic (rules) inside the ETL transformation. The other plugin sends the data to a server running the rule engine and executes the business logic on the server.

Besides the Pentaho plugins, the rule engine can be used in any Java related software; e.g in Kafka comsumers or producers, in Hadoop map reduce or e.g. a java based web application.