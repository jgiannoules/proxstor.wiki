The ProxStor Web Application is built into a [WAR](https://en.wikipedia.org/wiki/WAR_%28Sun_file_format%29) file for running in any Java EE container.

### Design

The web application interfaces with the outside world in a [REST](https://en.wikipedia.org/wiki/Representational_State_Transfer)ful [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) interface. Based on these interactions, it then interacts with the back-end property graph database to fulfill the request.

### REST Interface

The RESTful web API is written in [Jersey](http://jersey.java.net).

#### Web Service Interface

The Web Services interface can roughly be broke into static and dynamic categories. In either case all URIs are relative to the same base. 

Base URI:
```
/proxstor-webapi/api/
```

* [[ Web Interfaces - Static ]]
* [[ Web Interfaces - Dynamic ]]

Or see the [[ Web API Quick Cheat Sheet ]]

### HTTP Response

@TODO

### Graph Relational Database Interface

ProxStor uses the [Tinkerpop](http://www.tinkerpop.com/) project providing a (mostly) agnostic interface into the Graph Database of choice. 
