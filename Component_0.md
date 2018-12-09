#  Basic Metrics Extractor
## IN PROGRESS
Component 0 ( _Basic Metrics Extractor_ from now on) is used in order to extract the basic information from the input-given _BPMN model_.
For the project's scope, a metric is defined as _**basic**_ _if it simply counts the number of an element - of the specified type - that is present in the model_ ( _e.g. number of parallel gateways splitting the flow, number of tasks, etc._ ).

This information is useful to have a **preliminary view** on the model's composition in terms of the elements used to model a particular business process.

Since there are almost _200_ basic metrics, instead of giving a detailed description of each one, they will be presented by their acronyms followed by the acronym's expansion, which should be pretty quite self-explanaitory most of the times.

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

BPMN 2.0 defines an activity as _a generic term for work that a company performs in a Process. An activity may be atomic (e.g. **Tasks**) or non-atomic (e.g. **Sub-Processes**)_.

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













