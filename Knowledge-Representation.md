## Scientific Domain Knowledge
We assume that a substantial amount of scientific background knowledge from the domain of interest will have been ingested and accessible through the knowledge services. This knowledge would have been acquired by extraction and curation from multiple sources by the knowledge extraction systems developed by ASKE TA1. The KG will have a general, high-level semantic model that describes the abstract types of entities and relationships. One of the main entities is the concept of _Quantity_ (we’ll called them _variables_ interchangeably), for example _velocity_ and _temperature_, with relationships to other entities of type _units_ and _value_ for example. A quantity may be related to other quantities, for instance, one being the derivative of another as in the case of velocity and position of an object. The semantic models will also define relationships typically found in scientific knowledge: taxonomic, part-of, and laws. 
For instance, the facts that: _airspeed_ is a _type of speed_, the _troposphere_ is _part of_ the _atmosphere_, the _speed of sound in air_ (_a_) is given by _a = sqrt(gamma * R * temp)_, where _gamma_ and _R_ are constant values specific to air. 

## Network Representation
The representation of scientific knowledge we just discussed will provide the context for the various reasoning tasks we will perform, especially for explanation and query generation. However, being general knowledge, it may not always be directly amenable to computation under specific circumstances. For that purpose, the KG will also store representations capturing how some variables influence the value of other variables. If the relationship between a set of variables is deterministic, as in the case of the speed-of-sound and temperature, then an equation like _a = sqrt(gamma * R * temp)_ fully defines the relationship and provides a way to compute it. In cases where the relationship is probabilistic, Bayesian Networks (BNs) have proven a useful formalism for capturing variable dependencies. For the sake of generality and uniformity, we adopt network representations for variable relationships of either kind, deterministic and probabilistic. This way, the representation conceptually based on networks will align nicely with the model format required by the DBN model execution framework. The relationship between speed of sound in air and temperature mentioned earlier will then be represented as the small KG depicted in Figure 2. The representation defines the network as a node with parent nodes (inputs) that determine or influence its value. The child node would have a number of properties attached to it that describe it, in particular, an equation (discrete case), a conditional probability table (probabilistic case) as in Figure 3, or possibly some other information that can be used to compute its value.

![Discrete var network](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/simple%20BN%201.png)

**Figure 2 Discrete variable networks.**

![Probabilistic var network](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/simple%20BN%202.png)

**Figure 3 Probabilistic variable network.**

These networks, which we will call DBNs, represent ways to compute the value of a variable under certain assumptions that will also be captured in the KG. DBNs will be treated as first-class objects with their own properties and links to other entities. This means the semantic model of KG would include _DBN_ and _Node_ concepts. Entities of type _DBN_ would typically be linked to a number of assumptions under which they are applicable. For instance, say the speed of sound DBN is denoted by _DBN1_, then the KG would link _DBN1_ to a condition stating that the medium is air. In general, assumptions may be _conditions_ that are true or false, such as range restrictions on the value of some variable, or _configuration_ assumptions, for instance that a DBN applies to a particular type of engine.

Our (in-progress) definition of DBN in the semantic model includes the definitions shown in Figure 4 in SADL [1].

![DBN sem model](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/DBN%20sem%20model.png)

**Figure 4 SADL statements defining DBN in the KG semantic model.**

Notice that _DBN_Node_ is defined as a type of quantity, i.e., DBN nodes directly correspond to variables defined in the scientific background knowledge part of the KG. We also require a distribution be specified for each node which will be used, if necessary, to sample values for the node.