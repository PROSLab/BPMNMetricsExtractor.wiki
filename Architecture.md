# Brief Introduction

The project architecture is defined by two main parts:
* **Metrics Extractor**
* **WebService**

Coming Soon: description of how these two components work together.

***

# Metrics Extractor Architecture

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

The BpmnFileOpener class is used to allow the user to choose a BPMN model to read. Once the user selects a BPMN model, its relative path is used by the extractor to locate the model from which it will start to extract data.
The following piece of code shows how the BpmnFileOpener class works:

```Java
public String openFile() {
	JFileChooser chooser = new JFileChooser(System.getProperty("user.dir"));
	FileNameExtensionFilter filter = new FileNameExtensionFilter("File BPMN", "bpmn");
	chooser.setFileFilter(filter);
	int returnVal = chooser.showOpenDialog(null);
	if (returnVal == JFileChooser.APPROVE_OPTION) {
		System.out.println("You chose to open file: " + chooser.getSelectedFile().getName());
	} else {
		System.exit(0);
	}
	return chooser.getSelectedFile().getAbsolutePath();
}	
```

* **BpmnBasicMetricsExtractor**

The BpmnBasicMetricsExtractor class computes all the basic metrics out of the data extracted from the model.
There are more than 200 differents functions that operate to extract metrics, once they come up with a result, it is added to the json file.
The following piece of code shows how the metrics are extracted by their respective method and added into the Json file under the "Basic Metrics" section.
```Java
public void runMetrics() {
	this.json.addBasicMetric("NT", this.getTasks());
	this.json.addBasicMetric("NCD", this.getComplexDecisions());
	this.json.addBasicMetric("NDOin", this.getDataObjectsInput());
        ...
}
```
* **BpmnAdvancedMetricsExtractor**

The BpmnAdvancedMetricsExtractor class works basically like the BpmnBasicMetricsExtractor, there are only two differences:
in order to extract some advanced metrics, this class needs to have some specific basic metrics values, so, a basicMetricExtractor is used by the class to provide those metrics.
The second difference is that the BpmnAdvancedMetricsExtractor class uses external classes to compute metrics that are more complicated than others, those complex metrics may also need dedicated functions or algorithms to be computed.
The extracted advanced metrics are added into the Json file under the "Advanced Metrics" section in the same way of the basic metrics:
```Java
public void runMetrics() {
	json.addAdvancedMetric("CLA", getConnectivityLevelBetweenActivities());
	json.addAdvancedMetric("CLP", getConnectivityLevelBetweenPartecipants());
	json.addAdvancedMetric("PDOPin", getProportionOfIncomingDataObjectsAndTotalDataObjects());
        ...
}
```
* **JsonEncoder**

Description

* **MySqlInterface**

Description

## ER Diagram
The following picture describes the ER Diagram of the MySql Database.
![ER Diagram](https://i.imgur.com/1279MBg.png)