Welcome to the proxstor wiki!

Proxstor is a tool for fast scalable proximity data storage & analysis processing.

```ascii
   < client >                  Android, iOS, Web, any
       |
  < cloud api >                RESTful (Jersey + Tinkerpop)
       |
< propery graph db >           OrientDB, neo4j, ...
                
```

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



* [[ Client ]]
* [[ Web API ]]
* [[ Property Graph (Backend) ]]

### Solution 

* [[ Basic Queries ]]
* [[ Evolution ]]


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