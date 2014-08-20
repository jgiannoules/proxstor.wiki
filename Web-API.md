The RESTful web API is written in [Jersey](http://jersey.java.net) and leverages the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice.

### Web Service Interface

Base URI:
```
/proxstor-webapi/api/
```
#### User Actions

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/users    | GET         | application/json |    | retrieve all users | Done
/users    | POST        |        | application/json | add new user returning new userId | Done
/users/{userid} | GET   | application/json |    | retrieve {userid} single user | Done
/users/{userid} | PUT   |        | application/json | update {userid} user | Done
/users/{userid} | DELETE|        |              | delete {userid} user | Done

User is an Edge in the graph. Refer to [[ User JSON ]] representation.

#### Knows

 URI Path | HTTP Method | Accept | Content-Type | Description | Status
----------|-------------|--------|--------------|-------------|-------
/users/{userid}/knows | GET | application/json | | retrieve all users {userid} knows | Done


#### Device Actions

/users/{userid}/devices | GET, POST | retrieve all devices<br> add new device
/users/{userid}/devices/{devid} | GET, POST, DELETE | retrieve, update, delete single device
/locations | GET, POST | retrieve all locations<br> add new location
/locations/{locid} | GET, PUT, DELETE | retrieve, update, delete single location
/locations/{locid}/sensors | GET, POST | retrieve all sensors<br> add new sensor
 /locations/{locid}/sensors/{sensorId} | GET, POST, DELETE | retrieve, update, delete single sensor