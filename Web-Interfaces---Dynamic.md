The dynamic components of the Web Interface provide the following operations:

* [Sense/Unsense](#senseunsense-actions) a sensor or environmental artifact
* [Check into/out-of](#checkincheckout-actions) a location
* Query (TBD)

[Un]sensing a sensor or environmental is a data push operation from client to the web interface. In this operation a partial Sensor object is POST-ed specifying either the sensor type/value or the sensor id (if the client knows the id from a sensor search query). ProxStor will determine from this partial information whether the sensed values are valid and infer the device's location. Checking into/out of a location implies the user his/herself is specifying a location. ProxStor will check for location validity, but this is a direct specification not an inference.

#### Sense/Unsense Actions

All sense related actions are relative to the URI:
````
/proxstor-webapp/api/sense/device/{devid}
````

URI | Method | Header | Description
----|--------|--------|------------
/   | POST   | Content-Type: application/json<br>Accept: application/json | report a sensor or environmental detected<br>If valid, returns Locality instance
/   | DELETE | Content-Type: application/json | report a sensor or environmental no longer detected

Here a device (devid) reports detecting a sensor or environmental artifact. The device is used by a User, and the sensor is in a Location. ProxStor will create a Locality instance associated with the User referencing the Location.

#### Checkin/Checkout Actions

All sense related actions are relative to the URI:
````
/proxstor-webapp/api/sense/device/{devid}
````

URI | Method | Header | Description
----|--------|--------|------------
/   | POST   | Content-Type: application/json<br>Accept: application/json | report a sensor or environmental detected<br>If valid, returns Locality instance
/   | DELETE | Content-Type: application/json | report a sensor or environmental no longer detected

Here a device (devid) reports detecting a sensor or environmental artifact. The device is used by a User, and the sensor is in a Location. ProxStor will create a Locality instance associated with the User referencing the Location.