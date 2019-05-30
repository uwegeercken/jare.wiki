Welcome to the jare wiki!

#### General
Jare is the Java Rule Engine. A rule engine written in Java to execute business rules against data. At the core the business rules are group together into rule groups. The groups form a certain logic. Inside the group the rules are connected using "and" and "or" conditions to form the logic. Additionally actions can be created which are executed when the group of rules passes or fails (or both).

#### Business Rules Maintenance Tool
The business rules are orchestrated in the Business Rules Maintenance Tool which is a web application also available here on this github account. It captures the rule logic in projects and a project can be exported and used with the rule engine. The tool uses a mysql/mariadb database to store the information.

Here is the link to the [Business Rules Maintenance Tool documentation](https://github.com/uwegeercken/rule_maintenance_documentation)

#### Pentaho Data Integration
For Pentaho Data Integration - the Pentaho ETL tool - two plugins are available to use the rule engine inside the ETL process. One plugin executes the business logic (rules) inside the ETL transformation. The other plugin sends the data to a server running the rule engine and executes the business logic on the server.

Here is the link to the plugin documentation: [Jare Plugin](https://github.com/uwegeercken/jareplugin/wiki)

#### Other usage
Besides the Pentaho plugins, the rule engine can be used in any Java related software; e.g in Kafka comsumers or producers, in Hadoop map reduce or e.g. a java based web application.

See the KafkaRuleEngine github repository at: [KafkaRuleEngine](https://github.com/uwegeercken/kafka-ruleengine)

Read my blog with details and examples to the rule engine, Kafka, Haddop, Nifi and others: [Datamelt Blog](https://datamelt.weebly.com/)