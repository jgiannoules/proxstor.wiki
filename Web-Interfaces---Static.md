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
/proxstor-webapp/api/users/
```

 URI     | Method | Header                         | Description
---------|--------|--------------------------------|---------------------
         | POST   | Content-Type: application/json | add new user<br> returning new userId in location header
{userid} | GET    | Accept: application/json       | retrieve {userid} single user
{userid} | PUT    | Content-Type: application/json | update {userid} user
{userid} | DELETE |                                | delete {userid} user

User is a Vertex in the graph. Refer to [[ User ]] representation.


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

Refer to [[ Device ]] for representation of Devices. Refer to [[ User ]] for representation of Users.


#### Locations Actions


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
