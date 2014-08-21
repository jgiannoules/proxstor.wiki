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

 URI Path    | HTTP Method | Status | Accept | Content-Type | Description
-------------|-------------|--------|--------|--------------|-------------
/admin/graph | GET         | Done   |        |              | obtain current running Graph database instance
/admin/graph | POST        | Done   | multipart/form-data | | create new Graph database using GraphFactory
/admin/graph | POST        | ~~TODO~~  | application/xml     | | create new Graph database using GraphFactory
/admin/graph | DELETE      | Done   |        |              | shutdown running Graph database instance

#### User Actions
 URI Path       | HTTP Method | Status | Accept | Content-Type | Description
----------------|-------------|--------|--------|--------------|-------------
/users          | GET         | Done   | application/json |    | retrieve all users
/users          | POST        | Done   |    | application/json | add new user returning new userId
/users/{userid} | GET         | Done   | application/json |    | retrieve {userid} single user
/users/{userid} | PUT         | Done   | application/json |    | update {userid} user
/users/{userid} | DELETE      | Done   |        |              | delete {userid} user

User is a Vertex in the graph. Refer to [[ User ]] representation.

#### Knows Actions

 URI Path                        | HTTP Method | Accept | Content-Type | Description | Status
---------------------------------|-------------|--------|--------------|-------------|-------
/users/{userid}/knows            | GET         |  application/json || retrieve all users {userid} knows | Done
/users/{useridA}/knows/{useridB} | POST |      || create a Knows relationship from useridA -> useridB | Done
/users/{useridA}/knows/{useridB} | DELETE |    || remove Knows relationship from useridA -> useridB | Done

Knows is an Edge in the graph. Today there are no properties associated with this Edge, so no associated JSON representation of the relationship. This may change in the future.

Refer to [[ User ]] for representation of Users.

#### Device Actions

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/users/{userid}/devices | GET | application/json|| retrieve all {userid}'s devices | Done
/users/{userid}/devices | POST | | application/json| add new device to {userid} | Done
/users/{userid}/devices/{devid} | GET | application/json || retrieve single device {devid} (must belong to {userid}) | ???
/users/{userid}/devices/{devid} | PUT | application/json || update single device {devid} | ???
/users/{userid}/devices/{devid} | DELETE |   | | delete {userid}'s single device {devid} | ???
/devices | 
/devices/{devid}

#### Location Actions

/locations | GET, POST | retrieve all locations<br> add new location
/locations/{locid} | GET, PUT, DELETE | retrieve, update, delete single location
/locations/{locid}/sensors | GET, POST | retrieve all sensors<br> add new sensor
/locations/{locid}/sensors/{sensorId} | GET, POST, DELETE | retrieve, update, delete single sensor