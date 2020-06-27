1. Clone the git repository at: https://github.com/GEGlobalResearch/DARPA-ASKE-TA2
2. cd into the sub-directory ModelExecutionManager/dbnSpecGenerator
3. Build this service using Maven, i.e., run the command:
                    ``mvn clean install``
4. Upon successful build, bring up the service by running the script ``startServices.sh`` (On Windows, this requires Cygwin or Git bash and the first line of run.sh and env.sh may need to be edited if the shell is in a location different from ``/bin/bash``).
5. By default, this service is set to run out of port ``46000``. If you wish to modify the port number, please replace the server.port configuration parameter within the startServices.sh with the desired port number.
6. The logs from the service execution can be accessed at ``logs/service.log`` under the ModelExecutionManager/dbnSpecGenerator sub-directory.  