1. Clone the git repository at: https://github.com/GEGlobalResearch/DARPA-ASKE-TA2
2. cd into the directory ASKE-Service
3. Open the file ``env.sh`` in an editor of your choice and suitably modify the following configuration settings:

   a.	DBN_PORT: The port on the host machine at which DBN service can be accessed. Also the port at which DBN service runs within its Docker container. Default value: 5050

   b.	JSON_GEN_PORT: The port on the host machine at which the input json generation service for DBN can be accessed. Also the port at which this service runs within its Docker container. Default value: 46000

   c.	FS_PATH: The full path to a local directory that will contain files (e.g., Python scripts containing ‘external equations’) that need to be accessed by the DBN service.
4.	Bring up the services by executing the run.sh script: ``./run.sh`` (On Windows, this requires Cygwin or Git bash and the first line of run.sh and env.sh may need to be edited if the shell is in a location different from ``/bin/bash``).  
This will pull the corresponding Docker images from Docker Hub, and instantiate DBN service and the json generation services within their respective Docker containers.
5. The script ``stop.sh`` can be used to shut down the services and ``status.sh`` for checking their status.  