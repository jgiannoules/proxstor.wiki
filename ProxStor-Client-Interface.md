## ProxStor Client Components

The client component is divided into two pieces. The first is the Connector, which provides a Java application native communication to ProxStor. The second is referred to as the ProxStor API and it includes the class definitions for all the JSON objects passed between client and server.

### ProxStor Connector

The ProxStor Connector package provides a Java client with:
* Simplified API for communicating with ProxStor
* Class definitions for objects which are exchanged between client and server.

### Simple Connector API

The ProxStor Connector class enables a client to:

* Connect to a running ProxStor instance 
* Manage the lifecycle of all exposed object types
* Perform device or user check-ins and check-out

All the client invocations of these methods involve handling of the ProxStor object types. The client does not need to be fluent in network communication design. Additionally, the connector returns simple Boolean status for operations. The client need not perform exception handling.

Please refer to the ProxStorConnector.java source file and the respective JavaDoc for more details.

### Class Definition API

The ProxStor Connector API package defines the following object types:
* User – Uniquely identifying a user of the ProxStor system. 
* Device – Uniquely identifying a user’s device. ProxStor enforces the relationship that a device is used my one and only one user.
* Location and LocationType – A location in the physical world as well as the type of location. Locations can be related to each other in either a nesting fashion or by defining the distance in between.
* Sensor and SensorType – A sense-able environmental element within a location. When a device detects a sensor the system can infer location. TODO: The term Sensor still feels backwards.
* Locality – Created whenever a user is within location. A Locality persistently records the user, device, sensor, location, and time information on each check in.

Please refer to the com.giannoules.proxstor.api source package and the respective JavaDoc for more details. The internals of the classes, for example how exactly a User is defined, is not critical to evaluate the feasibility of ProxStor. The above classes have purposefully been designed to provide a basic level of expressiveness. Real deployments would want to capture much more information.