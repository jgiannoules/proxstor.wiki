Create a database
```
orientdb> create database plocal:../databases/ProxStor
```

Create schema
```
orientdb {ProxStor}> create class Person extends V
orientdb {ProxStor}> create class Device extends V
orientdb {ProxStor}> create class Sensor extends V
orientdb {ProxStor}> create class Location extends V
orientdb {ProxStor}> create class Own extends E
orientdb {ProxStor}> create class Proximate extends E
orientdb {ProxStor}> create class In extends E
```