## Setup

Create a database
```
create database plocal:../databases/ProxStor
```

Create schema
```
create class Person extends V
create class Device extends V
create class Sensor extends V
create class Location extends V
create class Own extends E
create class Proximate extends E
create class In extends E
```

Populate some vertices
```
create vertex Person set name = 'Jim'
create vertex Device set name = 'Nexus 5', type = 'Mobile'
create vertex Sensor set name = 'iBeacon', type = 'BLE'
create vertex Location set name = 'Study'
```

Populate some edges
```
create edge Own from (select from Person where name = 'Jim') to (select from Device where name = 'Nexus 5')
create edge Proximate from (select from Device where name = 'Nexus 5') to (select from Sensor where name = 'iBeacon')
create edge In from (select from Sensor where name = 'iBeacon') to (select from Location where name = 'Study')
```

Which should look like
```
Person         Own        Device       Proximate      Sensor      In      Location
'Jim'       -------->    'Nexus 5'   ------------>   'iBeacon'  ------>    'Study'
```

Confirm content

```
orientdb {ProxStor}> browse class Person

----+-----+----+-------
#   |@RID |name|out_Own
----+-----+----+-------
0   |#11:0|Jim |#12:0  
----+-----+----+-------
orientdb {ProxStor}> browse class Device

----+-----+-------+------+------+-------------
#   |@RID |name   |type  |in_Own|out_Proximate
----+-----+-------+------+------+-------------
0   |#12:0|Nexus 5|Mobile|#11:0 |#13:0        
----+-----+-------+------+------+-------------
orientdb {ProxStor}> browse class Sensor

----+-----+-------+----+------------
#   |@RID |name   |type|in_Proximate
----+-----+-------+----+------------
0   |#13:0|iBeacon|BLE |#12:0       
----+-----+-------+----+------------
orientdb {ProxStor}> browse class Location

----+-----+-----
#   |@RID |name 
----+-----+-----
0   |#14:0|Study
----+-----+-----
```

## Basic Queries

What device(s) does "Jim" own?
```
orientdb {ProxStor}> select name from (select expand( out('Own') ) from Person where name = 'Jim' )

----+-----+-------
#   |@RID |name   
----+-----+-------
0   |#-2:1|Nexus 5
----+-----+-------

1 item(s) found. Query executed in 0.002 sec(s).
```

Who owns a "Mobile" type device?
```
orientdb {ProxStor}> select name from (select expand( in('Own') ) from Device where type = 'Mobile' )

----+-----+----
#   |@RID |name
----+-----+----
0   |#-2:1|Jim 
----+-----+----

1 item(s) found. Query executed in 0.003 sec(s).
```

Where was "Jim" last known to be?
```
orientdb {ProxStor}> select name from (select expand( out('Own').out('Proximate').out('In')) from Person where name = 'Jim' )

----+-----+-----
#   |@RID |name 
----+-----+-----
0   |#-2:1|Study
----+-----+-----

1 item(s) found. Query executed in 0.005 sec(s).
```

Who is in the "Study"?
```
orientdb {ProxStor}> select name from (select expand( in('In').in('Proximate').in('Own') ) from Location where name = 'Study' )

----+-----+----
#   |@RID |name
----+-----+----
0   |#-2:1|Jim 
----+-----+----

1 item(s) found. Query executed in 0.006 sec(s).
```

Move on to [[ orientdb representing current location ]]