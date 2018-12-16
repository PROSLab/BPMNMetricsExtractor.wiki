# JSON Encoder and MySqlInterface

Component 2 ( JSONEncoder and MysqlInterface from now on) is used to initialize a **JSON** file which will be lately filled with all the metrics extracted from the BPMN model. It provides methods to add basic and advanced metrics into it and also a method to create unique ID based on the BPMN model file name and the time of creation.

The MysqlInterface permanently saves the JSON file into the database. The database is composed by three different tables:
* Basic Metrics
* Advanced Metrics
* Header

Each table corresponds to an entry of the JSON file, infact, the database architecture completely reflects the JSON structure.
