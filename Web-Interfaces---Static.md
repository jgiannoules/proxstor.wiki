The static components of the Web Interface provide CRUD interfaces for:

* [Users](#users-actions)
* [Devices](#device-actions)
* [Locations](#locations-actions)
* [Sensors](#sensors-actions)
* [Search](#search-actions)
* [ProxStor Administration](#administrative-actions)


#### Users Actions

All User actions relative to the URI:
```
/proxstor-webapp/api/users
```

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | POST   | Content-Type: application/json | add new user<br>new userid in location header
/{userid} | GET    | Accept: application/json       | retrieve userid
/{userid} | PUT    | Content-Type: application/json | update userid user
/{userid} | DELETE |                                | delete userid user

User is a Vertex in the graph. Refer to [[ User ]] representation.


#### Device Actions

All Device actions relative to the URI:
```
/proxstor-webapp/api/users/{userid}/devices
```
Thus all Device actions here are in the context of a single userid.

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | GET    | Accept: application/json       | retrieve all userid's devices
/         | POST   | Content-Type: application/json | add new device to userid<br>new devid in location header
/{devid}  | GET    | Accept: application/json       | retrieve single device devid belonging to userid
/{devid}  | PUT    | Conent-Type: application/json  | update single device devid belonging to userid
/{devid}  | DELETE |                                | delete userid's single device devid

Device is a Vertex in the graph. Refer to [[ Device ]] representation.


#### Locations Actions

All Location actions relative to the URI:
```
/proxstor-webapp/api/locations
```

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | POST   | Content-Type: application/json | add new location<br>new locid in location header
/{locid}  | GET    | Accept: application/json       | retrieve locid
/{locid}  | PUT    | Content-Type: application/json | update locid user
/{locid}  | DELETE |                                | delete locid user

Location is a Vertex in the graph. Refer to [[ Location ]] representation.



#### Sensors Actions


#### Administrative Actions

Administrative tasks happen from the base URI of
```
/admin
```
##### Graph Database Administration

 URI Path    | HTTP Method | Status | Accept | Content-Type | Description
-------------|-------------|--------|--------|--------------|-------------
/admin/graph | GET         | Done   |        |              | obtain current running Graph database instance
/admin/graph | POST        | Done   | multipart/form-data | | create new Graph database using GraphFactory
/admin/graph | POST        | _TODO_ | application/xml     | | create new Graph database using GraphFactory
/admin/graph | DELETE      | Done   |        |              | shutdown running Graph database instance
