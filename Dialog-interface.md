The user interface of the system is a "chat" like page where the user can pose queries in SADL control English and obtain textual answers and visualizations of models used to compute the answers. A dialog page is a file with a .dialog extension that the user opens on the Eclipse IDE. The demo environment has pre-existing dialog files for the demo scripts (Demo_prognostics.dialog, Demo_interaction.dialog, Demo_calibration.dialog, Demo_hypothesis.dialog). 

A dialog page typically has a URI statement that uniquely identifies the page followed by a set of import statements at the top. The import statements specify the semantic models (knowledge graphs) to be used in the dialog. These include any relevant semantic domain models (e.g., hypersonics.sadl in our case) and any domain independent models (e.g., metamodel.sadl).

Below the URI and import headers, the user can type queries and the system will respond with any computed answers and it will also Eclipse web-browser tabs to display model visualizations.

Being a prototype, the dialog page works but it still has some issues. It can get into a state that every key stroke triggers an attempt to answer a query. The easier way to get back to a clean dialog state, is to comment out all queries and results currently on the dialog page and then delete any unwanted text.

If the Eclipse project (ASKE_KG_Models in the "Project Explorer" tab), you can go back to a clean state by deleting the OwlModels folder, selecting the project ASKE_KG_Models, and clicking Project->Clean.

