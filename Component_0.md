#  Basic Metrics Extractor
## IN PROGRESS
Component 0 ( _Basic Metrics Extractor_ from now on) is used in order to extract the basic information from the input-given _BPMN model_.
For the project's scope, a metric is defined as _**basic**_ _if it simply counts the number of an element - of the specified type - that is present in the model_ ( _e.g. number of parallel gateways splitting the flow, number of tasks, etc._ ).

This information is useful to have a **preliminary view** on the model's composition in terms of the elements used to model a particular business process.

Since there are almost _200_ basic metrics, instead of giving a detailed description of each one, they will be presented by their acronyms followed by the acronym's expansion, which should be pretty self-explanatory most of the times.

Therefore, each metric will be of the form: **Acronym**: _expansion_.      
  
The metrics will then be divided in macro-categories as defined by the _[BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)_.
* [**Flow Objects**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#flow-objects-related-metrics)
* [**Data**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#data-related-metrics)
* [**Connecting Objects**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#connecting-objects-related-metrics)
* [**Swimlanes**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#swimlanes-related-metrics)
* [**Artifacts**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#artifacts-related-metrics)
* [**Others**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#other-basic-metrics)

_For further information about the BPMN elements, please refer to the [BPMN 2.0 Specification](https://www.omg.org/spec/BPMN/2.0/)_

 
## Flow Objects related metrics

_Flow Objects_ define the behavior of a **Business Process**. There exists three types of Flow Objects:
1. [**Activities**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#activities-related-metrics)
2. [**Events**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#events-related-metrics)
3. [**Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#gateways-related-metrics)

The majority of the metrics implemented by the **Basic Metrics Extractor** are related to this macro-category.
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
* **NSFA**: _number of Sequence Flows between Activities_

***

### Events related metrics

An **Event** is _something that happens during the course of a Process. These events affect the flow of the model and usually have a cause or an impact_.

Based on when they affect the flow, the events can be categorized in:
* [**Start Events**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#start-events-related-metrics) - that indicate where a Process will start
* [**Intermediate Events**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#intermediate-events-related-metrics) - that may happen between a Start and an End Event, _affecting the flow of the Process_.
* [**End Events**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#end-events-related-metrics) - that indicate where a Process will end.

Furthermore, _Events_ can have a **type** (e.g. _Message Start Event_ indicates a Start Event triggered by the catching of a message). Formally, the type of an Event is known as its **Event Definition**.
An Event that has more than one definition is defined as a **Multiple Event**.

* **NEV**: _number of Events_
* **NCATEV**: _number of Catch Events_
* **NTHEV**: _number of Throw Events_
* **NSFE**: _number of outgoing Sequence Flows from Events_
 
are the most generic Events related metrics.

In the following, more specific metrics will be presented, according to the categorization showed before.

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

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NSTEV**: _number of Start Events_
* **NSTMEV**: _number of Start Message Events_
* **NSTCOEV**: _number of Start Conditional Events_
* **NSTSIGEV**: _number of Start Signal Events_
* **NSTTEV**: _number of Start Timer Events_
* **NSTMUEV**: _number of Start Multiple Events_
* **NSTPMUEV**: _number of Start Parallel Multiple Events_

### Intermediate Events related metrics

Intermediate Events happens between a Start and an End Event, affecting the flow of the Process.
They can have both a cause - or _trigger_ - (_**Intermediate Catch Events**_) or an impact - or _result_ - (_**Intermediate Throw Events**_). 

Furthermore, Intermediate Events can be _attached to the boundary of an Activity_, in which case they are known as _**Boundary Events**_. Boundary Events are triggered by an _Exception in the normal flow of the Process_ and can be **Interrupting** or **Non-Interrupting**, based on whether they interrupt the Activity that triggered them or not.

#### Intermediate Catch Events related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NICEV**: _number of Intermediate Catch Events_
* **NICOMCEV**: _number of Intermediate Compensation Catch Events_
* **NICONCEV**: _number of Intermediate Conditional Catch Events_
* **NILCEV**: _number of Intermediate Link Catch Events_
* **NIMCEV**: _number of Intermediate Message Catch Events_
* **NISIGCEV**: _number of Intermediate Signal Catch Events_
* **NIMUCEV**: _number of Intermediate Multiple Catch Events_
* **NIPMUCEV**: _number of Intermediate Parallel Multiple Catch Events_

#### Intermediate Throw Events related metrics 

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:

* **NITEV**: _number of Intermediate Throw Events_
* **NICOMTEV**: _number of Intermediate Compensation Throw Events_
* **NIESCTEV**: _number of Intermediate Escalation Throw Events_
* **NILTEV**: _number of Intermediate Link Throw Events_
* **NIMTEV**: _number of Intermediate Message Throw Events_
* **NISIGTEV**: _number of Intermediate Signal Throw Events_
* **NIMUTEV**: _number of Intermediate Multiple Throw Events_

#### Boundary Events related metrics
* **NBEV**: _number of Boundary Events_

For greater clarity, the other metrics related to Boundary Events will be presented in relation to their _interrupting_ characteristic.

#### 1. Interrupting Boundary Events related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NIBEV**: _number of Interrupting Boundary Events_
* **NIBCANCEV**: _number of Interrupting Boundary Cancel Events_
* **NIBCOMPEV**: _number of Interrupting Boundary Compensation Events_
* **NIBCOEV**: _number of Interrupting Boundary Conditional Events_
* **NIBERREV**: _number of Interrupting Boundary Error Events_
* **NIBESCEV**: _number of Interrupting Boundary Escalation Events_
* **NIBMEV**: _number of Interrupting Boundary Message Events_
* **NIBSIGEV**: _number of Interrupting Boundary Signal Events_
* **NIBTEV**: _number of Interrupting Boundary Timer Events_

#### 2. Non-Interrupting Boundary Events related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NBNIEV**: _number of Non-Interrupting Boundary Events_
* **NBNIMEV**: _number of Non-Interrupting Boundary Message Events_
* **NBNITEV**: _number of Non-Interrupting Boundary Timer Events_
* **NBNICONEV**: _number of Non-Interrupting Boundary Conditional Events_
* **NBNISIGEV**: _number of Non-Interrupting Boundary Signal Events_
* **NBNIESCEV**: _number of Non-Interrupting Boundary Escalation Events_
* **NBNIMUEV**: _number of Non-Interrupting Boundary Multiple Events_
* **NBNIPMUEV**: _number of Non-Interrupting Boundary Parallel Multiple Events_

### End Events related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NENDEV**: _number of End Events_
* **NENDCEV**: _number of End Cancel Events_
* **NENDCOMEV**: _number of End Compensation Events_
* **NENDERREV**: _number of End Error Events_
* **NENDESCEV**: _number of End Escalation Events_
* **NENDMEV**: _number of End Message Events_
* **NENDSIGEV**: _number of End Signal Events_
* **NENDTEREV**: _number of End Terminate Events_
* **NENDMUEV**: _number of End Multiple Events_

***

### Gateways related metrics

Gateways _are used to control the divergence and convergence of the sequence flows (Edges connecting the BPMN elements)_.
In general, if a Gateway has more than one outgoing Sequence Flow, it is said to be a **split gateway**.
If a gateway has more than one incoming Sequence Flow instead, it is said to be a **join gateway**.

This characteristic has been taken into account when implementing the _gateways related basic metrics_, in order to gather more information about the analyzed model.

There exists five type of gateways:
* [**Exclusive Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#exclusive-gateways-related-metrics)
* [**Inclusive Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#inclusive-gateways-related-metrics)
* [**Parallel Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#parallel-gateways-related-metrics)
* [**Event-based Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#event-based-gateways-related-metrics)
* [**Complex Gateways**](https://github.com/PROSLab/BPMN_Metadata_Extractor/wiki/Component_0#complex-gateways-related-metrics)

The generic basic metrics related to gateways are:
* **NGA**: _number of Gateways_
* **NFDG**: _number of Flow-Dividing Gateways_
* **NFJG**: _number of Flow-Joining Gateways_
* **NFJDG**: _number of Flow-Joining and Dividing Gateways_
* **NSFG**: _number of outgoing sequence flows from Gateways_

In the following, the metrics will be presented based on the Gateway's type they refer to.

#### Exclusive Gateways related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NEDDB**: _number of Exclusive Data-Based Decisions_
* **NFDEXG**: _number of Flow-Dividing Exclusive Gateways_
* **NFJEXG**: _number of Flow-Joining Exclusive Gateways_
* **NFJDEXG**: _number of Flow-Joining and Dividing Exclusive Gateways_

#### Inclusive Gateways related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NID**: _number of Inclusive Decisions_
* **NFDIG**: _number of Flow-Dividing Inclusive Gateways_
* **NFJIG**: _number of Flow-Joining Inclusive Gateways_
* **NFJDIG**: _number of Flow-Joining and Dividing Inclusive Gateways_

#### Parallel Gateways related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NPG**: _number of Parallel Gateways_
* **NFDPG**: _number of Flow-Dividing Parallel Gateways_
* **NFJPG**: _number of Flow-Joining Parallel Gateways_
* **NFJDPG**: _number of Flow-Joining and Dividing Parallel Gateways_

#### Event-Based Gateways related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NEDEB**: _number of Event-Based Decisions_
* **NFDEBG**: _number of Flow-Dividing Event-Based Gateways_
* **NFJEBG**: _number of Flow-Joining Event-Based Gateways_
* **NFJDEBG**: _number of Flow-Joining and Dividing Event-Based Gateways_

#### Complex Gateways related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NCD**: _number of Complex Decisions_
* **NFDCG**: _number of Flow-Dividing Complex Gateways_
* **NFJCG**: _number of Flow-Joining Complex Gateways_
* **NFJDCG**: _number of Flow-Joining and Dividing Complex Gateways_

***

## Data related metrics

During the execution a Business Process, _data may be produced_. **Data Objects** _provide information about what Activities require to be performed and/or what they produce.

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:

* **NDO**: _number of Data Objects_
* **NDOR**: _number of Data Object References_
* **NDSTA**: _number of Data States_
* **NDSTO**: _number of Data Stores_
* **NInDI**: _number of Input Data Items_
* **NOutDI**: _number of Output Data Items_
* **NDOin**: _number of Data Objects that are input of activities_
* **NDOout**: _number of Data Objects that are output of activities_

***

## Connecting Objects related metrics

Connecting Objects _are particular objects useful to connect Flow Objects to each other, establishing an order of execution - **in the case of Sequence Flows** - or to exchange other information_.
There are four _Connecting Objects_:
* **Sequence Flows** - used to show the order that Activities will be performed in a Process
* **Message Flows** - used to show the exchange of Messages between _Participants_ in a Process
* **Associations** - used to link information and _Artifacts_ with BPMN graphical elements
* **Data Associations** - used to move data between _Data Objects_ and inputs and outputs of _Activities_

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NSEQF**: _number of Sequence Flows_
* **NMF**: _number of Message Flows_
* **NASO**: _number of Associations_
* **NDA**: _number of Data Associations_
* **NDInA**: _number of Data Input Associations_
* **NDOutA**: _number of Data Output Associations_

***

## Swimlanes related metrics

Swimlanes _are a a way of grouping the modelling elements of the BPMN_.
There exists two kinds of _Swimlanes_:
* **Pools** - used for partitioning a set of _Activities_ from other _Pools_ (_**B2B context**_)
* **Lanes** - used to organize and categorize _Activities_. A Lane is a _sub-partition within a Process_

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NP**: _number of Pools_
* **NL**: _number of Lanes_

***

## Artifacts related metrics

Artifacts _are used to provide additional information about the Process_. The standardized _Artifacts_ are:
* **Groups** - grouping of graphical elements that are within the same _Category_
* **Text Annotations** - mechanism to provide additional _text information for the reader of the BPMN Diagram_

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NART**: _number of Artifacts_
* **NTEXA**: _number of Text Annotations_

***

## Other basic metrics

This category contains all the metrics that were too generic to fit in only one of the previous category (_e.g. number of Base Elements_) or that simply couldn't fit any (_e.g. number of Formal Expressions_).

However, to keep things organized, the metrics will still be organized in _semantic groups_ where possible.

#### Generic metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:

* **NBEL**: _number of Base Elements_
* **NCEL**: _number of Callable Elements_
* **NCOL**: _number of Collaborations_
* **NDEF**: _number of Definitions_
* **NDOC**: _number of Documentations_
* **NENDP**: _number of End Points_
* **NFLEL**: _number of Flow Elements_
* **NFLNO**: _number of Flow Nodes_
* **NInS**: _number of Input Sets_
* **NINTNO**: _number of Interaction Nodes_
* **NIAEL**: _number of Item Aware Elements_
* **NIDEF**: _number of Item Definitions_
* **NLOOPCH**: _number of Loop Characteristics_
* **NMILCH**: _number of Multi Instance Loop Characteristics_
* **NOP**: _number of Operations_
* **NOutS**: _number of Output Sets_
* **NPROC**: _number of Processes_
* **NPROP**: _number of Properties_
* **NRE**: _number of Root Elements_

#### Conversations related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NCONV**: _number of Conversations_
* **NCCO**: _number of Call Conversations_
* **NCONVAS**: _number of Conversation Associations_
* **NCONVL**: _number of Conversation Links_
* **NCONVN**: _number of Conversation Nodes_
* **NSC**: _number of Subconversations_

#### Resources related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NRES**: _number of Resources_
* **NRESP**: _number of Resource Parameters_
* **NRESPB**: _number of Resource Parameter Bindings_
* **NRESR**: _number of Resource Roles_
* **NRESAEX**: _number of Resource Assignment Expressions_

#### Expressions related metrics
The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NEXP**: _number of Expressions_
* **NAC**: _number of Activation Conditions_
* **NCOCON**: _number of Completion Conditions_
* **NCOND**: _number of Conditions_
* **NCONDEX**: _number of Condition Expressions_
* **NFOREX**: _number of Formal Expressions_
* **NLOOPCA**: _number of Loop Cardinalities_
* **NTC**: _number of Time-Cycles_
* **NTDA**: _number of Time Dates_
* **NTDU**: _number of Time Durations_


#### Correlations related metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NCORK**: _number of Correlation Keys_
* **NCORP**: _number of Correlation Properties_
* **NCORPB**: _number of Correlation Property Bindings_
* **NCORPRE**: _number of Correlation Property Retrieval Expressions_
* **NCORS**: _number of Correlations Subscriptions_


#### Performers related metrics 

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NPER**: _number of Performers_
* **NHP**: _number of Human Performers_
* **NPO**: _number of Potential Owners_


#### Other metrics

The _basic metrics_ implemented by the **Basic Metrics Extractor** for this category are:
* **NASI**: _number of Assignments_
* **NAUD**: _number of Auditings_
* **NCVAL**: _number of Category Values_
* **NCBDEF**: _number of Complex Behavior Definitions_
* **NERR**: _number of Errors_
* **NESC**: _number of Escalations_
* **NEXT**: _number of Extensions_
* **NEXTEL**: _number of Extension Elements_
* **NGC**: _number of Global Conversations_
* **NIMP**: _number of Imports_
* **NINTE**: _number of Interfaces_
* **NIOB**: _number of IO Bindings_
* **NIOS**: _number of IO Specifications_
* **NMES**: _number of Messages_
* **NMESFA**: _number of Message Flow Associations_
* **NMON**: _number of Monitorings_
* **NPAS**: _number of Participant Associations_
* **NPM**: _number of Participant Multiplicities_
* **NREL**: _number of Relationships_
* **NREN**: _number of Renderings_
* **NSC**: _number of Scripts_
* **NSI**: _number of Signals_
* **NTEX**: _number of Texts_

















































