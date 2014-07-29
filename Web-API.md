The RESTful web API is written in [Jersey](http://jersey.java.net) and leverages the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice.

### Web Service Interface

Resource | URI Path | HTTP Method(s)
---------|----------|---------------
UsersResource | /users | GET, POST
UserResource | /users/{userid} | GET, PUT, DELETE
DevicesResource | /users/{userid}/devices | GET, POST
DeviecResource | /users/{userid}/devices/{devid} | GET, POST, DELETE