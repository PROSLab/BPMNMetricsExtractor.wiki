# Brief Introduction

The project architecture is defined by two main parts:
* **Metric Extractor**
* **WebService**

Coming Soon: description of how these two components work together.

***

# Metric Extractor Architecture

The _Metric Extractor_ is the main component of the whole project, it's purpose is to read a _BPMN_ file and extract different kinds of _data_ from it.
The _data_ is used by the program to compute all the _Basic_ and _Advanced Metrics_, the _Metrics_ will then be stored into a _Json_ file.
The process ends when all the information stored into the _Json_ file are saved into a _MySql database_, bound to their related _BPMN_ model.

All the Metric Extractor components are described in the Project Class Diagram section of this page.

## Project Class Diagram
The following picture describes the _Metric Extractor Class Diagram_.

![Project Class Diagram](https://i.imgur.com/09MjXL8.png)

### Classes Description
* **BpmnModelReader**

The BpmnModelReader class is the main class of the project.
It starts the execution of the metrics computation when a new BPMN file is opened by the BpmnFileOpener, it builds a new Json file and it sets up a new Database Connection.

```Java
private void test() {
        //Create a new modelInstance out of the new read BPMN file
	BpmnModelInstance modelInstance = Bpmn.readModelFromFile(loadedFile);

        //Build a new JsonEncoder, basicExtractor and advExtractor
	JsonEncoder jsonEncoder = new JsonEncoder(loadedFile.getName());
	BpmnBasicMetricsExtractor basicExtractor = new BpmnBasicMetricsExtractor(modelInstance, jsonEncoder);
	BpmnAdvancedMetricsExtractor advExtractor = new BpmnAdvancedMetricsExtractor(basicExtractor, jsonEncoder);

	//Run all the metrics computation and saves them into the Json file
        basicExtractor.runMetrics();
	advExtractor.runMetrics();
	jsonEncoder.getBasicMetricsValues();
	jsonEncoder.getAdvancedMetricsValues();
	jsonEncoder.getHeaderValues();

	//Connect to db and saves metrics into it
        MySqlInterface db = new MySqlInterface();
	db.connect();
	db.saveMetrics(jsonEncoder);
	db.closeConnection();
}

public static void main(String[] args){
        //run test() on new modelReader
	BpmnFileOpener fileOpener = new BpmnFileOpener();
	BpmnModelReader modelReader = new BpmnModelReader(fileOpener.openFile());
	modelReader.test();
}
```

* **BpmnFileOpener**

Description

* **BpmnBasicMetricsExtractor**

Description

* **BpmnAdvancedMetricsExtractor**

Description

* **JsonEncoder**

Description

* **MySqlInterface**

Description

## ER Diagram
The following picture describes the ER Diagram of the MySql Database.
![ER Diagram](https://i.imgur.com/1279MBg.png)