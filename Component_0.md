#  Basic Metrics Extractor
## IN PROGRESS
Component 0 ( _Basic Metrics Extractor_ from now on) is used in order to extract the basic information from the input-given _BPMN model_.
For the project's scope, a metric is defined as _**basic**_ _if it simply counts the number of an element - of the specified type - that is present in the model_ ( _e.g. number of parallel gateways splitting the flow, number of tasks, etc._ ).

This information is useful to have a **preliminary view** on the model's composition in terms of the elements used to model a particular business process.

Since there are almost _200_ basic metrics, instead of giving a detailed description of each one, we'll take a look at the _private methods_ used to count the number of elements in a model.  
The metrics will then be divided in macro-categories as defined by the _BPMN Standard_
* **Activities**
* **Conversations**
* **Data**
* **Events**
* **Gateways**
* **Swimlanes**
* **Others**

and presented by their name, which is pretty self-explainatory most of the times.
