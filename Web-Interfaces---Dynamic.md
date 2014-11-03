The dynamic components of the Web Interface provide the following operations:

* [Device Check-in](#device-check-in-actions) reporting a sensor or environmental artifact
* [User Check-in](#user-check-in-actions) to a location
* [Query] (#query-actions)
  * [Fixed Format] (#fixed-format)
  * [Complex] (#complex)

[Un]sensing a sensor or environmental is a data push operation from client to the web interface. In this operation a partial Sensor object is POST-ed specifying either the sensor type/value or the sensor id (if the client knows the id from a sensor search query). ProxStor will determine from this partial information whether the sensed values are valid and infer the device's location. Checking into/out of a location implies the user his/herself is specifying a location. ProxStor will check for location validity, but this is a direct specification not an inference.

#### Device Check-in Actions

All Device check-in actions are relative to the URI:
````
/proxstor-webapp/api/checkin/device/{devid}/sensor
````

URI | Method | Header | Description
----|--------|--------|------------
/   | POST   | Content-Type: application/json<br>Accept: application/json | report a sensor or environmental detected by {devid}<br><br>If valid, returns Locality instance
/   | DELETE | Content-Type: application/json | report a sensor or environmental no longer detected by {devid}
/{sensorid} | POST | | Shortcut for device to report sensing {sensorid}
/{sensorid} | DELETE | | Shortcut for device to report no longer sensing {sensorid}
Here a device (devid) reports detecting a sensor or environmental artifact. The device is used by a User, and the sensor is in a Location. ProxStor will create a Locality instance associated with the User referencing the Location.

See [[ Sensor ]]<br>
See [[ Locality ]]

#### User Check-in Actions

All User related check-in are relative to the URI:
````
/proxstor-webapp/api/checkin/user/{userid}
````

URI | Method | Header | Description
----|--------|--------|------------
/   | GET    | Accept: application-json | get {userid}'s current Locality
/location/{locid}/   | POST   | Accept: application/json | report a user {userid} as being in location {locid}<br><br>If valid, returns Locality instance
/location/{locid}/   | DELETE |  | report that user {userid} no longer in location {locid}

Here a User (userid) reports being in Location {locid}. The request is taken literally. ProxStor will create a Locality instance associated with the User referencing the Location.

#### Query Actions

ProxStor dynamic data queries come in two forms:

1. Quick fixed-format for the most common queries
2. Two-phase complex queries

##### Fixed Format

##### Complex

Complex queries involve two phases. In the first phase the client submits the query and receives in return a query id. After an acceptable interval the client queries ProxStor for the results matching the returned query id. If the query is completed, ProxStor will return the results and drop it from memory. If the query is in progress ProxStor will return status indicating such.