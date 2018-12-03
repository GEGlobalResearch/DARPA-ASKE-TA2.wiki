A query statement specifies the desired output variables, the given inputs, assumptions, and optionally a type of inference (prognosis, counterfactual, etc). The inputs are variables for which the user has observational data. The query specifies the location or source of the data along with the input variable. The user can also specify a number of parameters for the model run, such as number of samples, number of time steps. Once a model is found, the user may be prompted for further parameter settings, such as particle filter options.

We plan to develop an extension of SADL for querying models in controlled-English. A simple example using a model of speed-of-sound and altitude may look as in Figure 5.

![Simple query](https://github.com/GEGlobalResearch/DARPA-ASKE-TA2/blob/master/Reports/M1/simple%20query.png)

**Figure 5 Simple query**