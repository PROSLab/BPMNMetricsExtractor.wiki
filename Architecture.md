# Brief Introduction

The **project architecture** is defined by three main _components_:
* [**BPMN Metadata Extractor**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture#bpmn-metadata-extractor)
* [**Extractor Rest API**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture#extractor-rest-api)
* [**User Interface**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Architecture#user-interface)

The **BPMN Metadata Extractor** represents the _core_ of the project, it takes a _BPMN model_ as input and he computes all the required metrics, saving them into a _JSON file_.

When all the metrics are computed, the _BPMN Metadata Extractor_ sends the final _JSON file_ to the **Extractor Rest API**, where it will be processed in order to be correctly downloaded by the user.

The **User Interface** is a simple interface that allows the user to select a _BPMN file_ from his local folders and download its respective _JSON file_ filled with all the extracted metrics.

***

# Metrics Extractor Architecture

The _Metric Extractor_ is the main component of the whole project, its purpose is to read a _BPMN_ file and extract different kinds of _data_ from it.
The _data_ is used by the program to compute all the _Basic_ and _Advanced Metrics_, the _Metrics_ will then be stored into a _Json_ file.
The process ends when all the information stored into the _Json_ file are saved into a _MySql database_, bound to their related _BPMN_ model.

All the Metric Extractor components are described in the Project Class Diagram section of this page.

## Project Class Diagram
The following picture describes the _Metric Extractor Class Diagram_.

![Project Class Diagram](http://oi64.tinypic.com/2enrxa9.jpg)

In the next sections we will explain how these packages work on their own and how they collaborate.
 
## BPMN Metadata Extractor
We now focus on the **bpmnMetadataExtractor** package:

![Extractor Package](http://oi68.tinypic.com/w0jfgz.jpg)

### Classes Description
* #### **BpmnModelReader**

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

* #### **BpmnFileOpener**

The BpmnFileOpener class is used to allow the user to choose a _BPMN model_ to read. Once the user selects a _BPMN model_, its relative path is used by the extractor to locate the model from which it will start to extract data.
The following piece of code shows how the _BpmnFileOpener_ class works:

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

* #### **BpmnBasicMetricsExtractor**

The _BpmnBasicMetricsExtractor_ class computes all the _basic metrics_ out of the data extracted from the _BPMN model_.
There are more than 200 differents functions that operate to extract metrics, once they come up with a result, it is added to the _Json file_.
The following piece of code shows how the metrics are extracted by their respective method and added into the _Json file_ under the "_Basic Metrics_" section.
```Java
public void runMetrics() {
	this.json.addBasicMetric("NT", this.getTasks());
	this.json.addBasicMetric("NCD", this.getComplexDecisions());
	this.json.addBasicMetric("NDOin", this.getDataObjectsInput());
        ...
}
```
* #### **BpmnAdvancedMetricsExtractor**

The _BpmnAdvancedMetricsExtractor_ class works basically like the _BpmnBasicMetricsExtractor_, there are only two differences:

in order to extract some _advanced metrics_, this class needs to have some specific _basic metrics_ values, so, a _basicMetricExtractor_ is used by the class to provide those metrics.

The second difference is that the _BpmnAdvancedMetricsExtractor_ class uses _external classes_ to compute some metrics that are more complicated than others, those _complex metrics_ may also need dedicated functions or algorithms to be implemented.

The extracted _advanced metrics_ are added into the _Json file_ under the "_Advanced Metrics_" section in the same way of the basic metrics:
```Java
public void runMetrics() {
	json.addAdvancedMetric("CLA", getConnectivityLevelBetweenActivities());
	json.addAdvancedMetric("CLP", getConnectivityLevelBetweenPartecipants());
	json.addAdvancedMetric("PDOPin", getProportionOfIncomingDataObjectsAndTotalDataObjects());
        ...
}
```
* #### **JsonEncoder**

The _JsonEncoder_ class is used by the extractor to initialize a _Json file_ which will be lately filled with all the _metrics_ extracted from the _BPMN file_.
It also provides methods to add _basic_ and _advanced metrics_ into it and also a method to create unique _ID_ based on the _BPMN model_ file name and the time of creation.

The _Json file_ is structured like so:
```Java
{
"Header":{},
"Basic Metrics":{},
"Advanced Metrics":{}
}
```
The _Header_ contains the unique **ID** of the _Json_, its creation date and the _BPMN model name_. The _ID_ will be really important when we will save this _Json file_ into the _database_, infact, it will serve as a bind for all the metrics extracted from the same _BPMN model_.

The _Basic Metrics part_ contains all the extracted _basic metrics_ and the _Advanced Metrics part_ contains all the extracted _advanced metrics_.

All we did to initialize the Json file is:
```Java
public void initializeJSON(){
	JSONObject header = new JSONObject();	
	JSONObject basicMetrics = new JSONObject();	
	JSONObject advancedMetrics = new JSONObject();	
	this.json.put("Header", header).put("Basic Metrics", basicMetrics).put("Advanced Metrics", advancedMetrics);	
}
```
The _JsonEncoder_ class also offers several method that will be used when we will export data from the _Json file_ into the _database_.
The method used to get _Header_'s data is the following:

```Java
public ArrayList<String> getHeaderValues() {
	JSONObject header = this.json.getJSONObject("Header");
	JSONArray namesArray = header.names();
	ArrayList<String> values = new ArrayList<String>();
	for (int i = 0; i < namesArray.length(); ++i) {
	values.add(header.getString(namesArray.getString(i)));
       }
return values;
}
```

To get the _basic_ and _advanced metrics_ the method used is the same of the _Header_.

* #### **MySqlInterface**

The _MySqlInterface_ class provides a way to connect the program to a _MySql Database_ to permanently save all the _extracted metrics_ to keep them organized and structured.

The following method creates a connection to the _database_:

```Java
public void connect() {
   try {
	Class.forName(DRIVER_CLASS);
	System.out.println("Connecting to database...");
	connection = DriverManager.getConnection(CONN_STRING,USERNAME,PASSWORD);
	System.out.println("Connected");
	statement = connection.createStatement();   
    } catch (SQLException | ClassNotFoundException e){
         System.err.println(e);
         closeConnection();
    } 
}
```

To save _basic metrics_ into the _database_ we use this method:

```Java
private String insertBasicMetricsString(JsonEncoder json) {
	String insertInto = "INSERT INTO BASIC_METRICS VALUES ("; //Query start
	ArrayList<Integer> basicMetricsValues = json.getBasicMetricsValues(); //Method called from the JsonEncoder class
	insertInto += "'" + json.getModelId() + "', ";
	for (int value : basicMetricsValues) {
		insertInto += "'" + Integer.toString(value) + "', ";
	}
	String toReturn = insertInto.substring(0, insertInto.length()-2);
	toReturn += ")";
	return toReturn;
}
```

Once we finish to insert all the metrics in the database we need to close the previously opened connection, to do so, we used this method:

```Java
public void closeConnection() {
       if (resultSet != null) {
           try {
            	resultSet.close();
            } catch (SQLException e) { /*ignored*/ }
        }
        if (statement != null) {
            try {
            	statement.close();
            } catch (SQLException e) { /*ignored*/ }
        }
        if (connection != null) {
            try {
            	connection.close();
            } catch (SQLException e) { /*ignored*/ }
        }
        System.out.println("Closing connection to database");
}
```

The _database_ structure is described in the next paragraph by using an _ER Diagram_.

### ER Diagram
The following picture describes the ER Diagram of the MySql Database.

![ER Diagram](http://oi68.tinypic.com/5lp3ir.jpg)

The _Model_Infos_ table stores the _ID_, _name_ and _upload date_ of every model that has been through the extraction phase.

The _ID_ is used as a **primary key** for the _Model_Infos_ table and as **secondary key** for the _Basic_Metrics_ and _Advanced_Metrics_ tables, so that every extracted metric is bound to its related _BPMN model_, all the metrics are stored in the _Basic_Metrics_ and the_ Advanced_Metrics_ tables divided by their kind.

The _Metric_Infos_ table is used to store _name_, _description_ and _source_ of all the extracted metrics, those information will be attached to every metric in order to give the user a comprehensive list of metrics and their detailed explanations.

## Extractor Rest API
![Extractor Rest API Package](http://oi65.tinypic.com/29ffprr.jpg)

The **Extractor Rest API** package provides a way for the _bpmnMetadataExtractor_ to enstablish a safe communication with the _User Interface_.

The following method it is used by the rest API to send the selected _BPMN model_ to the _BPMN Metadata Extractor_ in order to be elaborated. When the extraction is completed, the same method sends back the processed _JSON file_ to the user.

```Java
@Path("/fileUpload")
	@POST
	@Consumes(MediaType.MULTIPART_FORM_DATA)
	@Produces(MediaType.APPLICATION_JSON)
	public Response extractMetrics(
			@FormDataParam("model") InputStream uploadedInputStream,
			@FormDataParam("model") FormDataContentDisposition fileDetail) {
		BpmnModelReader metricsExtractor = new BpmnModelReader();
		String fileName = fileDetail.getFileName().substring(0, fileDetail.getFileName().lastIndexOf('.'));
		String json = metricsExtractor.getJsonMetrics(uploadedInputStream, fileName);
		return  Response.ok((Object)json).
				header("Content-Disposition","attachment; filename = " + fileName + ".json").
				build();
	}
```

## User Interface
![User Interface](http://oi66.tinypic.com/zxjrpl.jpg)

The **UserInterface** workpackage consists of a simple _web interface_ that represents a point of access for users that want to use the _BPMN Metadata Extractor_.

Currently the web interface is basically a simple _HTML_ page that allows the user to upload a _BPMN model_ from its local device and to download the resultant _JSON file_.

The _User Interface_ sends the _BPMN Model_ using the following _HTML form_:

```html
<form action="extractorRest/api/fileUpload" method="post" enctype="multipart/form-data">
```
Which is directly linked to the path of the `extractMetrics()` method of the Extractor Rest API using the 
`action="extractorRest/api/fileUpload"` attribute.
