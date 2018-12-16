# JSON Encoder and MySqlInterface

**Component 2** ( _JSONEncoder and MysqlInterface_ from now on) is used to initialize a **JSON** file which will be lately filled with all the metrics extracted from the BPMN model by execution of the **Basic Metrics Extractor** and the **Advanced Metrics Extractor**. It provides methods to store _basic_ and _advanced metrics_ and also a method to create a unique ID based on the _BPMN model file name_ and the _time of creation_.

The **MysqlInterface** permanently saves the **JSON file** into the _database_. The _database_ is composed by three different tables:
* Basic Metrics
* Advanced Metrics
* Header

Each table corresponds to an entry of the _JSON file_, infact, the _database_ architecture completely reflects the _JSON_structure.
