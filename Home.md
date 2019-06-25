Welcome to the proxstor wiki!

Proxstor is a system for flexible scalable proximity data storage & analysis processing.

```ascii
    < client >                  Android, iOS, Web, any
        |
  < cloud api >                 RESTful (Jersey + Tinkerpop)
        |
< property graph db >           OrientDB, neo4j, ...
                
```

Motivated by the proliferation of mobile devices and the expansion of digital fingerprints residing in fixed infrastructure I believe it will be possible to maintain a repository of location and their fingerprints. These fingerprints may include unique identifying information from a wireless access point, a Bluetooth device, Bluetooth Low Energy beacons, Near-Field Communication devices, or other emerging technologies. With these being (relatively) fixed to a location it is possible to infer the location of a mobile device based on these small observations. A database to maintain this information would potentially need to support tens of millions of locations with many times the number of fingerprints. On top of this layer would reside information on hundreds of millions of users and their devices. Each encounter with a location is stored, thus the database needs to maintain _billions_ of such encounters.

ProxStor is an attempt to answer whether a Graph Relational Database can handle such a workload. The data models used for Users, Devices, Locations, Sensors, Proximities, etc. are designed to enable this evaluation, but are not necessarily as data rich as a real-world application would require.

This Wiki is used to document the evolution of the projet. The main output of this effort is a report on the project and an evaluation of the feasibility of the goal. 

### Model

While the refinement of ProxStor will be an evolutionary process, the immediate approach is to get the _static model_ domain functioning well enough to enable the _dynamic model_. 

##### Static
_Static_ refers to objects and relationships which change (relatively) infrequently. This includes:

* Users and their relationship to other Users
* Devices and their relationship to Users
* Locations and their relationship to other Locations
* Sensors<sup>*</sup> and their relationship to Locations

<sup>*</sup>Sensors are planned to be renamed since they are actually the opposite of sensors - they are the things being _sensed_.

##### Dynamic
_Dynamic_ refers to those relationships which change frequently, the objects which are created as a result of interaction, and the flexible query capabilities of the system. This includes:

* Maintaining current context on all Users (including stating _I don't know_) 
* Handling Devices (and by inference Users) entering/leaving Locations (infered from Sensors)
* Storing these Proximity results persistently and provinding back-end Data Model scaling to queries across a large graph
* Answering User-centric queries in an efficient manner. For example:
 * which of my friends is currently closest to me?
 * has anyone I know been here recently?
 * who has eaten around here in the last week?
* Enabling more expensive (including possibly offline) queries of any nature

### Components

The project includes the following software components:

* [[ ProxStor Web Application  ]]
* [[ ProxStor Client Interface ]]
* [[ ProxStor Test Applications ]]
* Tuning and evaluation of [[ Property Graph (Backend) ]] solutions

### Solution 

* [[ Query Examples ]]
* [[ Evolution ]]

### Report

ProxStor is the project backing my Master's Report.

See [[ Report ]] for more information.

### Resources

Helpful resources for this project:
* Neo4j website 
* [Blueprints Wiki](https://github.com/tinkerpop/blueprints/wiki)
* OrientDB website
* Jersey website
* [[ web links ]]
* [[ Graph Databases (O'Reilly) ]]


### Attic

* [[ Development Process ]]