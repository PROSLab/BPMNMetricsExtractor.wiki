# JSON Encoder and MySqlInterface

**Component 2** ( _JSONEncoder_ and _MysqlInterface_ from now on) is used to initialize a **JSON** file, which will be filled with all the metrics extracted from the BPMN model by the **Basic Metrics Extractor** and the **Advanced Metrics Extractor**, and to save those metrics into a MySql database.

## JSON Encoder

The **JSON Encoder** provides the methods that the extractor needs to initialize and build a _JSON file_.
_JSON_ stands for **JavaScript Object Notation** and it is a very popular file format used exchange data between applications or in client/server communication.

Following it is the [JSON format description](https://en.wikipedia.org/wiki/JSON) taken by Wikipedia:
>  In computing, JavaScript Object Notation (JSON) is an open-standard file format that uses human-readable text to transmit data objects consisting of attribute–value pairs and array data types (or any other serializable value).

We found useful to have all the extracted metrics stored into a _JSON file_ so we could have a reliable data format that would allow us to manage those metrics in the most secure yet flexible way. 

A first initialization of the _JSON file_ ensures that all the _metrics_ extracted are kept organized in different sections, that will allow the _extractors_ to insert all the data contained in the _JSON file_ right into the _database_ without further computational efforts.

Another great advantage of having a _JSON file_ initialized is that it provides a way for the **Basic Metrics Extractor** and the **Advanced Metrics Extractor** to gradually save the extracted _metrics_ right into the _JSON file_ as soon as they are computed.

As it is shown in the [Architecture](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture) section of this Wiki, the JSON file is initialized like so: 
```JavaScript
{
"Header":{},
"Basic_Metrics":{},
"Advanced_Metrics":{}
}
```
The _Header_ section contains the following fields:

```JavaScript
{
"Creation_Date":,
"Creation_Time":,
"File_Name":,
"id":
}
```

The _id_ is really important because it will serve as a primary key in the database, it is calculated using a customized hash function that use data taken from the specific _BPMN model_.

As their names suggests, the _Basic_Metrics_ and the _Advanced_Metrics_ section of the _JSON file_ contain all the extracted metrics divided by their respective type.
Since the extracted _metrics_ are more than _240_ altogether, we will report only few of them just to show the structure of these sections:

```JavaScript
{
"NT":,
"NCD":,
"NDOin":,
"NDOout":,
...
}
```

## MySqlInterface
The **MysqlInterface** permanently saves the **JSON file** into the _database_. The _database_, as shown in the [Architecture](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture#er-diagram) section of this Wiki, is composed by four different tables:

* Model_Infos
* Basic_Metrics
* Advanced_Metrics
* Metrics_Infos

The _JSON file_ structure is pretty much reflected on the _database_, the only difference can be found in the _Metrics_Infos_ table.

The _MySqlInterface_ class provides all the methods needed to open a connection with the _database_, store data and then close the previously opened connection.

Those methods have already been reported in the [Architecture](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture#mysqlinterface) section.



