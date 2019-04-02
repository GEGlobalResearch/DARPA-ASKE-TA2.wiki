In Phase 1 of ASKE TA2, we have developed a working prototype that accepts user queries in SADL control English for computing the value of variables given the value of a set of "input" variables. The system uses a knowledge graph containing semantic definitions of "equations" or functions and attempts to assemble a model to answer the query. From each model found for the query, the system generates a DBN specification and requests the DBN execution framework to execute it. 

In addition to presenting the results of the model execution to the user on the dialog interface, the system also creates a visualization of the models. The visualization shows a graph where the nodes are the variables in the model and the edges are labeled by the ID of the equation that relates the two connecting variables. As a form of further explanation of the model for the user, the system shows the input variables in yellow. It also shows the equation expression used to compute a variable when the user hovers over the node with the mouse. 

Currently the system handles Prognostic, Calibration, and Hypothesis generation for datasets. We have also added ad-hoc queries that let the user interactively retrieve the set of equations used in an assembled model during a dialog interaction and a query to retrieve all available equations that compute a given variable type. Although these are ad-hoc queries, we added them to show that such information about the query, the generated models, and results is available in the knowledge graph after executing the queries and hint at the potential use of this information to provide more elaborate explanations of the models and the results as we further develop the system.

The current prototype makes a fairly large number of simplifying assumptions: 
* It assumes that input and output semantic types (variable types) are explicitly defined for each equation.
* It does not deal with variable units either in description nor in computation.
* For hypothesis generation, it assumes there is at most one output variable in the dataset.
* Also for hypothesis, if a model that includes all variables in the dataset is not found, it doesn't attempt to do anything else.

Our next steps will be to remove these assumptions and implement the additional features.