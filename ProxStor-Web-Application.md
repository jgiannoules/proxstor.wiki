The ProxStor Web Application is built into a [WAR](https://en.wikipedia.org/wiki/WAR_%28Sun_file_format%29) file for running in any Java EE container.

### Design

The web application interfaces with the outside world in a [REST](https://en.wikipedia.org/wiki/Representational_State_Transfer)ful [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) interface. Based on these interactions, it then interacts with the back-end property graph database to fulfill the request.

#### REST Interface

The RESTful web API is written in [Jersey](http://jersey.java.net). See below for more information on the interface.

#### Graph Relational Database Interface

ProxStor uses the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice. 

### Web Service Interface

The Web Services interface can roughly be broke into static and dynamic categories. In either case all URIs are relative to the same base. 

Base URI:
```
/proxstor-webapi/api/
```

* [[ Web Interfaces - Static ]]
* [[ Web Interfaces - Dynamic ]]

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
/admin/graph | POST        | _TODO_ | application/xml     | | create new Graph database using GraphFactory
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

 URI Path                        | HTTP Method | Status | Accept | Content-Type | Description
---------------------------------|-------------|--------|--------|--------------|-------------
/users/{userid}/knows            | GET         | Done   | application/json |    | retrieve all users {userid} knows
/users/{useridA}/knows/{useridB} | POST        | Done   |        |              | create a Knows relationship from useridA -> useridB
/users/{useridA}/knows/{useridB} | DELETE      | Done   |        |              | remove Knows relationship from useridA -> useridB
/users/knows/{userid}            | GET         | Done   | application/json |    | retrieve all users _who know_ {userid}

Knows is an Edge in the graph. Today there are no properties associated with this Edge, so no associated JSON representation of the relationship. This may change in the future.

Refer to [[ User ]] for representation of Users.

#### Device Actions

 URI Path                       | HTTP Method | Status | Accept | Content-Type | Description
--------------------------------|-------------|--------|--------|--------------|-------------
/users/{userid}/devices         | GET         | Done   | application/json |    | retrieve all {userid}'s devices
/users/{userid}/devices         | POST        | Done   |    | application/json | add new device to {userid}
/users/{userid}/devices/{devid} | GET         | _TODO_ | application/json |    | retrieve single device {devid} (must belong to {userid})
/users/{userid}/devices/{devid} | PUT         | _TODO_ |    | application/json | update single device {devid}
/users/{userid}/devices/{devid} | DELETE      | _TODO_ |    |                  | delete {userid}'s single device {devid}
/devices                        | GET         | Done   | application/json |    | retrieve all devices system wide
/devices/{devid}                | GET         | _TODO_ | application/json |    | retrieve specific {devid}

Refer to [[ Device ]] for representation of Devices.

#### Location Actions

/locations | GET, POST | retrieve all locations<br> add new location
/locations/{locid} | GET, PUT, DELETE | retrieve, update, delete single location
/locations/{locid}/sensors | GET, POST | retrieve all sensors<br> add new sensor
/locations/{locid}/sensors/{sensorId} | GET, POST, DELETE | retrieve, update, delete single sensor