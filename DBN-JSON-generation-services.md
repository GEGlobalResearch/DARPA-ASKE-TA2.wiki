The JSON generation service is a key lightweight component that enables the management of model execution by an execution framework (such as DBN) within the KApEESH architecture. While these services are not directly visible to the end-user (i.e, you would not interface with these directly, the knowledge services invoke them on behalf of the user), they act as the glue between the upstream knowledge services and the downstream model execution services, and is responsible for bi-directional exchange of information between the two:

* High-level specifications of the scientific knowledge (such as models and equations) derived by the knowledge services to fulfill a user query, and the user-intent (e.g., prognosis, calibration, hypothesis) are translated into low-level specifications that the DBN execution service can understand and act upon.

* This service also provides the knowledge services some minor additional context within which to interpret the results from the DBN model execution service.

***

The JSON generation service has been implemented using Java and SpringBoot framework. Minimum requirements for running this service include Java 1.8+ and SpringBoot 2.x (with embedded Tomcat).

To install and start up these services oneself, please do the following:

* Compilation

$ cd /path/to/DARPA-ASKE-TA2/ModelExecutionManager/dbnSpecGenerator

$ mvn clean install


* Starting up the service:

$ export JAR=/path/to/DARPA-ASKE-TA2/ModelExecutionManager/dbnSpecGenerator/target/dbnSpecGenerator-1.0-SNAPSHOT.jar

$ java -jar $JAR --server.port=**PORT NUMBER**

On the AWS EC2 instance, these JSON generation services have already been started and currently run on port 46000, and can be accessed at: http://localhost:46000/swagger-ui.html


***

There are two main REST endpoints of interest:

* /dbn/SADLResultSetToJson: 
This service takes as input the nodes and equations determined by the knowledge services, along with the user intent and any observational data that the user may provide. The response is a JSON object that encapsulates all this varied information using a convenient tabular form. 

* /dbn/jsonGenerator:
This service takes as input the tabular JSON response from the previous service and generates the precise specification needed to run the model within the DBN execution framework. The response is a JSON specification that can be directly fed to the DBN model execution service.

***

The main tenets guiding the design and development of this service were flexibility and portability:

* We wanted the low-level (framework-specific) model specification generation to be its own standalone entity, and not be baked into the knowledge services. This way, the knowledge services can stay agnostic of the underlying model execution framework. If the DBN model execution were to be modified and entirely replaced in the future, this service layer would abstract away a lot of the changes to cause minimal disruption to the knowledge services layer.

* As both the upstream knowledge and downstream model execution services were rapidly evolving over the course of Phase 1, we wanted to design the services in such a manner that would be flexible enough to keep up with these frequent updates. In hindsight, our design decision to have a flexible tabular json as an intermediate format helped us better keep up with changes to the primary services.

