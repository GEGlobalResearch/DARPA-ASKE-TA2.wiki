As we said earlier, the main components of the architecture are the KG store and the DBN execution framework. The KG store can be any RDF/Sparql compliant triplestore such as Virtuoso or AWS Neptune. KGs will be exposed within the architecture through a number of _Knowledge Services_ implemented through GE’s open-source Semantic Tool Kit (SemTK). 

![Architecture](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/architecture%20diagram.png) 
**Figure 1 Architecture**

SMQL (Scientific Model Query Language) will be used to express queries. The SMQL interpreter (labeled 1 in Fig. 1) will automatically translate a query into a small KG that will be ingested and suitably connected to other knowledge in the KG store. A query processing module will then find and set up a DBN model to compute an answer. The output of this module will be a model configuration in Json format readily acceptable for execution in the DBN framework. 

Another system module (labeled 2 in Fig. 1) will parse the results of the execution and produce meta-data describing the execution and the results. To process the results, the module will need to access query information through the Knowledge Services in order to associate the results with the corresponding identifiers. For instance, the results must be linked to the object that represents the query in the KG, to the output variables, units, etc. The meta-data is essentially a small KG that represents the model execution event. 
