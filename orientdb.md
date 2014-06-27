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

Populate some vertices
```
orientdb {ProxStor}> create vertex Person set name = 'Jim'
orientdb {ProxStor}> create vertex Device set name = 'Nexus 5', type = 'Mobile'
orientdb {ProxStor}> create vertex Sensor set name = 'iBeacon', type = 'BLE'
orientdb {ProxStor}> create vertex Location set name = 'Study'
```

Populate some edges
```
orientdb {ProxStor}> create edge Own from (select from Person where name = 'Jim') to (select from Device where name = 'Nexus 5')
orientdb {ProxStor}> create edge Proximate from (select from Device where name = 'Nexus 5') to (select from Sensor where name = 'iBeacon')
orientdb {ProxStor}> create edge In from (select from Sensor where name = 'Beacon') to (select from Location where name = 'Study')
```