## Introducing Camunda
The official [Camunda documentation](https://docs.camunda.org/manual/7.7/introduction/) defines Camunda in the following way:
> Camunda is a Java-based framework supporting BPMN for workflow and process automation, CMMN for Case Management and DMN for Business Decision Management. 

We decided to use [Camunda BPMN Model API](https://docs.camunda.org/javadoc/camunda-bpm-platform/7.7/?org/camunda/bpm/model/bpmn/instance/package-summary.html) because it offered a clean and easy way to extract data from existing BPMN models in Java.

To read a BPMN model, for instance, all we need to use is:

```Java
File file = new File("PATH/TO/MODEL.bpmn");
BpmnModelInstance modelInstance = Bpmn.readModelFromFile(file);
```

And all we did to extract the number of occurrences of a specific element in the model  is:

```Java
int numberOfTasks = modelInstance.getModelElementsByType(taskType).size();
```
Once we gathered all the different datas from the BPMN model we were able to procede with the metrics computation.