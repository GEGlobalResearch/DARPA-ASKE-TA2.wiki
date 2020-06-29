This page describes how to install all the system components.

## Requirements
* Java 8
* Docker
* Graphviz

## Component Installation
### SWI-Prolog (Only needed if assumption checking is enabled)
1. Download SWI-Prolog from https://www.swi-prolog.org/download/stable and install it on your machine.
2. Add the path to the bin directory to the system path (Windows only).

### DBN Specification Generation Services and DBN Execution Service
There are two alternatives for model execution service: K-CHAIN and DBN. 
Instructions for installing K-CHAIN are available here

1. Clone the git repository at: https://github.com/GEGlobalResearch/DARPA-ASKE-TA2
2. cd into the directory ASKE-Service
3. Open the file ``env.sh`` in an editor of your choice and suitably modify the following configuration settings:

   a.	DBN_PORT: The port on the host machine at which DBN service can be accessed. Also the port at which DBN service runs within its Docker container. Default value: 5050

   b.	JSON_GEN_PORT: The port on the host machine at which the input json generation service for DBN can be accessed. Also the port at which this service runs within its Docker container. Default value: 46000

   c.	FS_PATH: The full path to a local directory that will contain files (e.g., Python scripts containing ‘external equations’) that need to be accessed by the DBN service.
4.	Bring up the services by executing the run.sh script: ``./run.sh`` (On Windows, this requires Cygwin or Git bash and the first line of run.sh and env.sh may need to be edited if the shell is in a location different from ``/bin/bash``).  
This will pull the corresponding Docker images from Docker Hub, and instantiate DBN service and the json generation services within their respective Docker containers.
5. The script ``stop.sh`` can be used to shut down the services and ``status.sh`` for checking their status.  

### Eclipse Dialog Interface
1. Download and install Eclipse for Java Developers, version 2018-12 or later, available from: https://www.eclipse.org/downloads/packages/
2. Download SADL v3.2.0.20191028_DARPA_ASKE_TA1 Update from:  
https://github.com/crapo/sadlos2/releases/tag/Answer-0.7

   a. Download the ZIP file under this release.

   b. From the Eclipse Help menu, select “Install New Software...”, then click on “Add...”.

   c. Click “Archive...” on the popup, browse to and Open the downloaded ZIP file. Then click on “Add”.

   d. Select “SADL 3” and follow the prompts to complete the installation process. On newer versions of Eclipse, a popup will show an option to “Update my installation to be compatible with the items being installed”.  Select it and click on “Next”.  

3.	Install ANSWER Dialog v1.0.0.20191028  from: 
https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/releases/tag/Answer-0.7
Follow the procedure used to install SADL in Step 2.
4.	From the “Window” menu (“Eclipse” on MacOS), select “Preferences”.
5.	On the LHS of the popup, select “Dialog” and modify the URLs of the various services as necessary. If running the services locally on your machine, the default values should work, but make sure the port numbers are the same as those specified in the ``env.sh`` file used to start the docker services. Make sure the “Use DBN” option is checked.
6.	Also in Preferences, select “SADL”, under “Translation Settings”, check “Use indefinite and definite articles in validation and translation” and under “Type Checking Settings” make sure the last two options are checked: “Property range specification required” and “Type checking issues as warning only”.
7.	The Eclipse interface requires an environment variable GraphVizPath set equal to the path to the bin directory of Graphviz. On Windows, it can be set in the standard way. On MacOS, it is necessary to open a Terminal and execute the command: 
``launchctl setenv GraphVizPath <graphviz path>/bin``
so that all apps (in particular Eclipse) can access it. This must be done before running Eclipse.

### Semantic Models and Assumption Checking Module
These steps create a sample project that includes semantic models from the Hypersonics domain, the assumption checking module, and a sample dialog file (demo.dialog).
1. Open Eclipse and under the File menu select “Import…”. 
2. In the popup, under “General” select “Existing Projects into Workspace” and click on “Next >”. 
3. Check “Select archive file” and browse to the folder “Sample-Projects” in the git repo https://github.com/GEGlobalResearch/DARPA-ASKE-TA2 (cloned earlier). Select the file ASKE.zip.
4. At this point you can open the file ``demo.dialog`` and try some of the queries by uncommenting them.
