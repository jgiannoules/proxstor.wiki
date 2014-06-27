Create a database
```
orientdb> create database plocal:../databases/ProxStor
```

Create custom vertices
```
orientdb {ProxStor}> create class Person extends V
orientdb {ProxStor}> create class Device extends V
orientdb {ProxStor}> create class Sensor extends V
orientdb {ProxStor}> create class Location extends V
```