The static components of the Web Interface provide CRUD interfaces for:

* [Users](#users-actions)
 * [Knows](#user-knows)
* [Devices](#device-actions)
* [Locations](#locations-actions)
 * [Within](#location-within)
 * [Nearby](#location-nearby)
* [Environmental](#environmental-actions)
* [Search](#search-actions)
* [Locality](#locality-actions)
* [ProxStor Administration](#administrative-actions)

Search actions are siloed to a specific object type (User, Devices, ...) while static component queries are formed with URI constructs. The static data returned has context assumed from the clients query. For example, querying ProxStor for all Users userId knows with a certain strength minStrength will return an array of Users without supporting metadata.

#### Users Actions

All User actions relative to the URI:
```
/proxstor-webapp/api/user
```

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | POST   | Content-Type: application/json<br>Accept: application/json | add new user;<br>new userid in location header
/{userid} | GET    | Accept: application/json       | retrieve userid
/{userid} | PUT    | Content-Type: application/json | update userid user
/{userid} | DELETE | n/a                            | delete userid user

User is a Vertex in the graph. Refer to [[ User ]] representation.

##### User Knows

All User Knows actions relative to the URI:
```
/proxstor-webapp/api/user/{userid}/knows/
```

The Knows relationship between Users is managed with:

URI                       | Method | Header                      | Description
--------------------------|--------|-----------------------------|---------------------
strength/{s}/                | GET    | Accept: application/json    | get users userid knows with min strength s (0 for all)
strength/{s}/user/{user2}  | POST | Accept: application/json | establish knows relationship with strength s from userid to user2
strength/{s}/user/{user2}  | PUT | Accept: application/json | update knows relationship with strength s from userid to user2
/user/{user2}  | DELETE | Accept: application/json | delete knows relationship from userid to user2
strength/{s}/reverse        | GET    | Accept: application/json    | get users who know userid with min strength s (0 for all)

Knows is an Edge in the graph with a property named strength.

Strength values should be a positive integer in the range [1 - 100] where 100 is the strongest relationship.

#### Device Actions

All Device actions relative to the URI:
```
/proxstor-webapp/api/user/{userid}/device
```
Thus all Device actions here are in the context of a single userid.

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | GET    | Accept: application/json       | retrieve all userid's devices
/         | POST   | Content-Type: application/json<br>Accept: application/json | add new device to userid;<br>new devid in location header
/{devid}  | GET    | Accept: application/json       | retrieve single device devid belonging to userid
/{devid}  | PUT    | Conent-Type: application/json  | update single device devid belonging to userid
/{devid}  | DELETE | n/a                            | delete userid's single device devid

Device is a Vertex in the graph. Refer to [[ Device ]] representation.


#### Locations Actions

All Location actions relative to the URI:
```
/proxstor-webapp/api/location
```

 URI      | Method | Header                         | Description
----------|--------|--------------------------------|---------------------
/         | POST   | Content-Type: application/json | add new location;<br>new locid in location header
/{locid}  | GET    | Accept: application/json       | retrieve locid
/{locid}  | PUT    | Content-Type: application/json | update locid user
/{locid}  | DELETE | n/a                            | delete locid user

Location is a Vertex in the graph. Refer to [[ Location ]] representation.


##### Location Within

The Within relationship allows a hierarchy to be established. For example, a room is inside a building, inside a postal code, etc. 

All Location Within actions relative to the URI:
```
/proxstor-webapp/api/location/{locid}/within
```

The Within relationship between Locations is managed with:

URI                | Method | Header                      | Description
-------------------|--------|-----------------------------|---------------------
/                  | GET    | Accept: application/json    | get locations within location locid
/reverse           | GET    | Accept: application/json    | get locations which contain location locid
/{locid2}          | GET    | n/a                         | tests whether locid is within locid2
/{locid2}          | POST   | n/a                         | establish that locid is within locid2
/{locid2}          | DELETE | n/a                         | remove locid from within locid2

A couple of details to note:
* within relationship is intended to be between n and n+1 layers of a hierarchy
* deleting a within relationship from the middle of a hierarchy will break the connection between levels

Within is an Edge in the graph with no properties.

##### Location Nearby

The Nearby relationship expresses that two Locations are relatively near each other. The relationship has the distance (in meters) property.

All Location Nearby actions relative to the URI:
```
/proxstor-webapp/api/location/{locid}/nearby/distance/{distance}/
```

The Nearby relationship between Locations is managed with:

URI                | Method | Header                      | Description
-------------------|--------|-----------------------------|---------------------
/                  | GET    | Accept: application/json    | get locations within distance 
/{locid2}          | GET    | n/a                         | tests whether locid is within distance of locid2
/{locid2}          | POST   | n/a                         | establish that locid is distance from locid2
/{locid2}          | PUT    | n/a                         | update distance between locid and locid2
/{locid2}          | DELETE | n/a                         | remove nearby relationship between locid and locid2

A couple of details to note:
* nearby relationship is intended to be between n and n+1 layers of a hierarchy
* deleting a nearby relationship from the middle of a hierarchy will break the connection between levels (if used)

Nearby is an Edge in the graph with a "distance" property.

#### Environmental Actions

All Envirnomental actions relative to the URI:
```
/proxstor-webapp/api/location/{locid}/environmental
```
Thus all Environmental actions here are in the context of a single locid.

 URI        | Method | Header                         | Description
------------|--------|--------------------------------|---------------------
/           | GET    | Accept: application/json       | retrieve all locid's environmentals
/           | POST   | Content-Type: application/json<br>Accept: application/json | add new environmental to locid;<br>new environmentalid in location header
/{environmentalid} | GET    | Accept: application/json       | retrieve single environmental environmentalid belonging to locid
/{environmentalid} | PUT    | Content-Type: application/json  | update single environmental environmentalid belonging to locid
/{environmentalid} | DELETE | n/a                            | delete locid's single environmental environmentalid

Environmental is a Vertex in the graph. Refer to [[ Environmental ]] representation.

#### Search Actions

All Search actions relative to the URI:
```
/proxstor-webapp/api/search
```

 URI        | Method | Header                         | Description
------------|--------|--------------------------------|---------------------
/users      | POST   | Content-Type: application/json<br>Accept: application/json | search users
/devices    | POST   | Content-Type: application/json<br>Accept: application/json | search devices
/locations  | POST   | Content-Type: application/json<br>Accept: application/json | search locations
/environmentals    | POST   | Content-Type: application/json<br>Accept: application/json | search environmentals

All POSTed data is partially specified representation of the respective object. 

#### Locality Actions

A Locality represents the bringing together of a device and a environmental (or a user and a location). The ProxStor system collects these localities through its lifetime. These are used to answer questions about a user's current and historic locations.

Manipulating a Locality is not very useful by itself (that's what checkin is for). These operations are provided mainly for development and testing purposes.

All Locality related operations are relative to the URI:
````
/proxstor-webapp/api/locality
````

URI | Method | Header | Description
----|--------|--------|------------
/   | POST   | Content-Type: application/json<br>Accept: application/json | add new Locality<br><br>If valid, returns Locality instance
/{localityid} | GET | Accept: application/json | retrieve {locationid} Locality
/{localityid} | PUT | Content-Type: application/json | Update {localityid} Locality
/{localityid} | DELETE |  | remove Locality {localityid} from the database
/user/{userid} | GET | Accept: application/json | retrieve {userid} User's Locality history (max 1024)


#### Administrative Actions

All Administrative actions relative to the URI:
```
/proxstor-webapp/api/admin
```

##### Graph Database Administration

  URI        | Method | Header                            | Description
-------------|--------|-----------------------------------|---------------------
/graph       | GET    | n/a                               | obtain current running Graph database instance
/graph       | POST   | Content-Type: multipart/form-data | create new Graph database using GraphFactory
/graph       | DELETE | n/a                               | shutdown running Graph database instance
