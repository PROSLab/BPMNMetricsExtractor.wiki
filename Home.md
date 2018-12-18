## Welcome to the BPMN_Metadata_Extractor wiki!

This project consists of a _Metadata Extractor_ built for _BPMN_ models.
It takes a _BPMN_ model as input and computes different kinds of metrics saving them into a _Json_ file which will be lately stored into a database.

The project is built upon several components:
* **Component 0:** Basic Metrics Extractor
* **Component 1:** Advanced Metrics Extractor
* **Component 2:** Json Encoder and Database Connection

Further information about components can be found in their respective sections of this Wiki.

The project uses the following technologies:
* **Programming Language:** Java 8
* **External Libraries:** Camunda 7.7, Jersey 2.2.7
* **Build Automation Tool:** Maven 
* **Server:** Tomcat 9.0
* **DBMS:** MySql 8.0.13