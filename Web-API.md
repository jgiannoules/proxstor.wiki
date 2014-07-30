The RESTful web API is written in [Jersey](http://jersey.java.net) and leverages the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice.

### Web Service Interface

Resource | URI Path | HTTP Method(s) | Description
---------|----------|----------------|------------
UsersResource | /users | GET, POST | retrieve all users<br> add new user
UserResource | /users/{userid} | GET, PUT, DELETE | retrieve, update, delete single user
DevicesResource | /users/{userid}/devices | GET, POST | retrieve all devices<br> add new device
DeviceResource | /users/{userid}/devices/{devid} | GET, POST, DELETE | retrieve, update, delete single device
LocationsResource | /locations | GET, POST | retrieve all locations<br> add new location
LocationResource | /locations/{locid} | GET, PUT, DELETE | retrieve, update, delete single location
SensorsResource| /locations/{locid}/sensors | GET, POST | retrieve all sensors<br> add new sensor
SensorResource | /locations/{locid}/sensors/{sensorId} | GET, POST, DELETE | retrieve, update, delete single sensor