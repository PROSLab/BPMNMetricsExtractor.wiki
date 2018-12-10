#  Basic Metrics Extractor
## IN PROGRESS
Component 0 ( _Basic Metrics Extractor_ from now on) is used in order to extract the basic information from the input-given _BPMN model_.
For the project's scope, a metric is defined as _**basic**_ _if it simply counts the number of an element - of the specified type - that is present in the model_ ( _e.g. number of parallel gateways splitting the flow, number of tasks, etc._ ).

This information is useful to have a **preliminary view** on the model's composition in terms of the elements used to model a particular business process.

Since there are almost _200_ basic metrics, instead of giving a detailed description of each one, they will be presented by their acronyms followed by the acronym's expansion, which should be pretty self-explanatory most of the times.

Therefore, each metric will be of the form: **Acronym**: _expansion_.      
  
The metrics will then be divided in macro-categories as defined by the _[BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)_.
* **Flow Objects**
* **Data**
* **Connecting Objects**
* **Swimlanes**
* **Artifacts**
* **Others**

_For further information about the BPMN elements, please refer to the [BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)_

 
## Flow Objects related metrics

_Flow Objects_ define the behavior of a **Business Process**. There exists three types of Flow Objects:
1. **Activities**
2. **Events**
3. **Gateways**

In the following, flow objects related metrics will be presented.

### Activities related metrics

BPMN 2.0 defines an **Activity** as _a generic term for work that a company performs in a Process. An activity may be atomic (e.g. **Tasks**) or non-atomic (e.g. **Sub-Processes**)_.

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NACT**: _number of Activities_
* **NCAC**: _number of Call Activities_
* **NT**: _number of Tasks_
* **NBRT**: _number of Business Rule Tasks_
* **NMT**: _number of Manual Tasks_
* **NRT**: _number of Receive Tasks_
* **NSCT**: _number of Script Tasks_
* **NSENT**: _number of Send Tasks_
* **NSERT**: _number of Service Tasks_
* **NUT**: _number of User Tasks_
* **NFDT**: _number of Flow-Dividing Tasks_
* **NFJT**: _number of Flow-Joining Tasks_
* **NFJDT**: _number of Flow-Joining and Flow-Dividing Tasks_
* **NSUB**: _number of Sub-Processes_
* **NTR**: _number of Transactions_

### Events related metrics

An **Event** is _something that happens during the course of a Process. These events affect the flow of the model and usually have a cause or an impact_.

Based on when they affect the flow, the events can be categorized in:
* **Start Events** - that indicate where a Process will start
* **Intermediate Events** - that may happen between a Start and an End Event, _affecting the flow of the Process_.
* **End Events** - that indicate where a Process will end.

Furthermore, _Events_ can have a **type** (e.g. _Message Start Event_ indicates a Start Event triggered by the catching of a message). Formally, the type of an Event is known as its **Event Definition**.

### Event Definitions related metrics

These metrics are useful to know the number of Events of a particular type in the considered _Business Process_.
The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NEVDEF**: _number of Event Definitions_
* **NCANEV**: _number of Cancel Events_
* **NCOMEV**: _number of Compensation Events_
* **NCONDEV**: _number of Conditional Events_
* **NERREV**: _number of Error Events_
* **NESCEV**: _number of Escalation Events_
* **NLEV**: _number of Link Events_
* **NMESEV**: _number of Message Events_
* **NSIEV**: _number of Signal Events_
* **NTEEV**: _number of Terminate Events_
* **NTEV**: _number of Timer Events_

### Start Events related metrics


















