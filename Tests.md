## Tests for "Applying Software Metrics to evaluate Business Process Models"' metrics
Most of the metrics presented in the paper are the same as some of the basic ones, so test are pretty straightforward.
The paper shows this model as an example:

![Test model 00](https://imgur.com/m1Tg5eL)

Its values are: 
* TNSE: 1
* TNIE: 4
* TNEE: 1
* TNE: 6
* TNT: 2
* TNCS: 4
* TNA: 6
* TNG: 4
* TNDO: 0
* CLA: 3
* CLP: 0
* PDOPIn: 0
* PDOPOut: 0
* PDOTOut: 0
* PLT: 0

Our tool extracts exactly the same values, except for the TNT and the TNCS. Probably this is caused by an issue with the original model, as it shows only 2 collapsed sub-processes and 4 normal task, despite the fact that the values reported in the paper are reversed.

## Tests for "Control-flow Complexity measurement of processes and weyuker’s properties"' metrics
The only metric present here is the Control-Flow Complexity.
No example is reported in the paper, so we made one that included every type of relevant gateway.

![Test model 01](https://imgur.com/WA8xIqY)

The result is correct and it is **7**:
* + 2 from the Exclusive Gateway
* + 3 from the Inclusive Gateway
* + 1 from the Parallel Gateway
* + 1 from the Uncontrolled Split

## Tests for "A Discourse on Complexity of Process Models"' metrics

For the first four metrics, we designed a process that has multiple type of activities and some gateways.

![Test model 02a](https://imgur.com/4gLB91r)

The results are:
* NOF: 11 (this is the same as TNSF)
* NOA: 5 (normal task, collapsed sub-processe, call activity, user task, manual task)
* NOAC: 8 (activities + 3 gateways)
* NOAJS: 8 (activities + 2 split gateways + 1 join gateway)

For the Halstead-based metrics, we added Data Objects to the previous model, as they are based mostly on those and on activities.

immagine modello 02b

The results are:
* HPC_V: 15.422064766172813 {(N1+N2)*log2(n1+n2) -> (7+3)*log2(7+3)}
* HPC_N: 15.509775004326936 {n1*log2(n1) + n2*log2(n2) -> }
* HPC_D: 9 {(n1/2)*(N2/n2) -> }

with
* n1 = 7
* n2 = 3
* N1 = 6
* N2 = 3


For the IC and the IC-related metrics, we use the same model for test, as it already has several type of activities.
The results are:
* NoI: 2
* NoO: 1
* Length: 5
* IC: 20 {Lenght * (NoI * NoO)^2 -> 5 * (2 * 1)^2}


## Tests for "On a quest for good process models: the cross-connectivity metric"'s metrics
The paper reports 3 models as examples: 

modello 04a
modello 04b
modello 04c

* First model's CC: 0,09131
* Second model's CC: in the paper -> 0.12486 // with BPMN Metadata Extractor -> 0.11056
* Third model's CC: 0.08503

## Tests for "Quality metrics for business process modeling"'s metrics
For the ICP and ECP, we created a model that presented both subprocess with tasks and flows inside and outside it, so that we would have the types of sequence flows that can cover every possible scenario for this metrics.

Immagine modello 05

The results are:
* ICP: 5
* ECP: 5
 
## Tests for "Adopting the Cognitive Complexity Measure for Business Process Models"' metrics
For this metric we created a model containing all the possibile case that can be recognized by it.



* W: 25

that is the sum of:
* Sequence: + 1
* Exclusive split Gateways with 2 branches: + 2
* Exclusive split Gateways with more than 2 branches: + 3
* Parallel Gateways: + 4
* Inclusive Gateways: + 7
* Subprocesses: + 2
* Multiple Instance Characteristics: + 6
* Cancel Events: + 1

## Tests for "Complexity metrics for business process models"' metrics
To test the Maxmimum and the Mean Nesting Depth we used the model used for the previous metrics, as it presents more than one Exclusive Gateway.

The results are:
* MaxND: 2
* MeanND: 1

The exclusive split gateways are sequential, and they are 2, therefore the value of the MaxND.
The sum of the ND of every node is 22, and the node themselves are 22, so the Mean is 1.

## Tests for "Cohesion and coupling metrics for workflow process design"'s metrics
To test the Coupling Metrics, we used a process that we specially created to have several types of activities, linked between them.

immagine testCP

The result is:
* CP: 0.114 

## Tests for "Metrics for Process Models"' metrics
We tested the following metrics with a model reported as an example in the paper. This is the model:

![Test model 08](https://imgur.com/AmFXoga)

The results are:
* Sn: 27
* Sequentiality: 0.344
* Diameter: 14
* Depth: 1
* GM: 8
* CH: 0.819
* CYC: 0.259
* TS: 2
* Density: 0.0413

## Tests for "What makes process models understandable?"'s metrics
We also tested the following metrics with the previous model.

* MCD: 3
* ACD: 3

## Tests for "Complexity metrics for Workflow nets"' metrics
We also tested the following metrics with the model for "Metric for Process Models".

* ECaM: 8
* ECyM: 23

## Tests for "Proposal of square metrics for measuring business process model complexity"'s metrics
We tested the following metrics with a model reported as an example in the paper. This is the model:

![Test model dsm/psm](https://imgur.com/qYOacfr)

* DSM: 3
* PSM: 4

## Tests for "Investigating layout complexity"'s metrics
We also tested the following metrics with the model for "Metric for Process Models".

* Layout_Complexity: -32.28

## Tests for "Guidelines on the aesthetic quality of UML class diagrams"' metrics
We tested this metric on nonRectilinearFlows, shapesPosition and various models that we modified with Signavio's modeler, to juxtapose the shapes, as it is not permitted in bpmn.io's modeler.
