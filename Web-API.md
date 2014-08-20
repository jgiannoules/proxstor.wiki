The RESTful web API is written in [Jersey](http://jersey.java.net) and leverages the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice.

### Web Service Interface

Base URI:
```
/proxstor-webapi/api/
```

#### Administrative Actions

Administrative tasks happen from the base URI of
```
/admin
```

##### Database Administration

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/admin/graph | GET      |        |              | obtain current running Graph database instance | Done
/admin/graph | POST     | | multipart/form-data | create new Graph database using GraphFactory | Done
/admin/graph | POST     | | application/xml     | create new Graph database using GraphFactory | Incomplete
/admin/graph | DELETE   |        |              | shutdown running Graph database instance | Done

#### User Actions

base URI: ```/users```

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/users    | GET         | application/json |    | retrieve all users | Done
/users    | POST        |        | application/json | add new user returning new userId | Done
/users/{userid} | GET   | application/json |    | retrieve {userid} single user | Done
/users/{userid} | PUT   |        | application/json | update {userid} user | Done
/users/{userid} | DELETE|        |              | delete {userid} user | Done

User is a Vertex in the graph. Refer to [[ User ]] representation.

#### Knows Actions

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/users/{userid}/knows | GET | application/json || retrieve all users {userid} knows | Done
/users/{useridA}/knows/{useridB} | POST |      || create a Knows relationship from useridA -> useridB | Done
/users/{useridA}/knows/{useridB} | DELETE |    || remove Knows relationship from useridA -> useridB | Done

Knows is an Edge in the graph. Today there are no properties associated with this Edge, so no associated JSON representation of the relationship. This may change in the future.
Refer to [[ User ]] for representation of Users.

#### Device Actions

/users/{userid}/devices | GET, POST | retrieve all devices<br> add new device
/users/{userid}/devices/{devid} | GET, POST, DELETE | retrieve, update, delete single device
/locations | GET, POST | retrieve all locations<br> add new location
/locations/{locid} | GET, PUT, DELETE | retrieve, update, delete single location
/locations/{locid}/sensors | GET, POST | retrieve all sensors<br> add new sensor
 /locations/{locid}/sensors/{sensorId} | GET, POST, DELETE | retrieve, update, delete single sensor