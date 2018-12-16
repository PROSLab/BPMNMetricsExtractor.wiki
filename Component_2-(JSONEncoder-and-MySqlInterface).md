# JSON Encoder and MySqlInterface

**Component 2** ( _JSONEncoder_ and _MysqlInterface_ from now on) is used to initialize a **JSON** file, which will be filled with all the metrics extracted from the BPMN model by the **Basic Metrics Extractor** and the **Advanced Metrics Extractor**, and to save those metrics into a MySql database.

## JSON Encoder
A first initialization of the _JSON file_ ensures that all the _metrics_ extracted are kept organized in different sections, that will allow the _extractors_ to insert all the data contained in the _JSON file_ right into the _database_ without further computational efforts.

Another great advantage of having a _JSON file_ initialized is that it provides a way for the **Basic Metrics Extractor** and the **Advanced Metrics Extractor** to gradually save the extracted _metrics_ right into the _JSON file_ as soon as they are computed.

As it is shown in the [Architecture](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture) section of this Wiki, the JSON file is initialized like so: 
```Java
{
"Header":{},
"Basic Metrics":{},
"Advanced Metrics":{}
}
```

## MySqlInterface
The **MysqlInterface** permanently saves the **JSON file** into the _database_. The _database_ is composed by three different tables:
* Basic Metrics
* Advanced Metrics
* Header

Each table corresponds to an entry of the _JSON file_, infact, the _database_ architecture completely reflects the _JSON_structure.
