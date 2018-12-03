A query statement specifies the desired output variables, the given inputs, assumptions, and optionally a type of inference (prognosis, counterfactual, etc). The inputs are variables for which the user has observational data. The query specifies the location or source of the data along with the input variable. The user can also specify a number of parameters for the model run, such as number of samples, number of time steps. Once a model is found, the user may be prompted for further parameter settings, such as particle filter options.

We plan to develop an extension of SADL for querying models in controlled-English. A simple example using a model of speed-of-sound and altitude may look as in Figure 5.

![Simple query](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/simple%20query.png)

**Figure 5 Simple query**

Given a query with output Y and inputs X1,…,Xk, the system needs to look for models that include nodes of types corresponding to Y,Xi, paths from each Xi to Y, and have assumptions compatible with those stated in the query. Note that it is not necessary for the Xi to be input nodes (without parents) and for Y to be an output (the parent of no other node). The DBN execution framework will suitably propagate values throughout the network given sufficient input to carry out the execution. If the DBN has an input node and the query does not specify an observational data source for it, the distribution specified for the node can be used to sample values. 

In the simplest case, at least one model is found that contains paths from all Xi to Y and the user can then review them and choose a preferred one for execution. On the other hand, if no such model is found, then the system will try to construct one by combining available DBNs as components of a larger model that includes all the variables in the query. Combining BNs is a challenging problem that has received some attention [2] [3] [4] and we will consider adapting ideas from that work, such as the notion of an _interface_ for component DBNs. This problem also takes us into hypothesis territory, which is discussed in a later section.
