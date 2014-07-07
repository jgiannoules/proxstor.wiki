The previous basic proximity schema didn't easily represent movement of devices (people) from one location to another, including historical location information.

Do facilitate this we will introduce the concept of Locality. Locality captures the who and where of the device (and by extension the user) movement. To enable complex queries we will capture:

- Device (and by extension user)
- Sensor (and by extension Location)
- Date/Time entered
- Date/Time exited
- Duration

Start out with a basic schema

```
create database plocal:../databases/ProxStor2

create class User extends V
create class Device extends V
create class Sensor extends V
create class Location extends V
create class Locality extends V

create class Uses extends E
create class Identifies extends E
create class Carried extends E
create class Sensed extends E
```

Load some sample data

```
create vertex User set name = 'Frank'
create vertex User set name = 'Sally'

create vertex Device set name = 'Nexus 5', type = 'Mobile'
create vertex Device set name = 'iPhone 5', type = 'Mobile'

create vertex Sensor set name = 'iBeacon', type = 'BLE'
create vertex Sensor set name = 'Free Wifi', type = 'WiFi'

create vertex Location set name = 'Starbucks'
create vertex Location set name = 'Commons Building'

create edge Uses from (select from User where name = 'Frank') to (select from Device where name = 'Nexus 5')
create edge Uses from (select from User where name = 'Sally') to (select from Device where name = 'iPhone 5')

create edge Identifies from (select from Sensor where name = 'Free Wifi') to (select from Location where name = 'Starbucks')
create edge Identifies from (select from Sensor where name = 'iBeacon') to (select from Location where name = 'Commons Building')

create vertex Locality set name = 'Previous Location of Frank', current=False
create edge Carried from (select from Locality where name = 'Previous Location of Frank') to (select from Device where name = 'Nexus 5')
create edge Sensed from (select from Locality where name = 'Previous Location of Frank') to (select from Sensor where name = 'iBeacon')

create vertex Locality set name = 'Current Location of Frank', current=True
create edge Carried from (select from Locality where name = 'Current Location of Frank') to (select from Device where name = 'Nexus 5')
create edge Sensed from (select from Locality where name = 'Current Location of Frank') to (select from Sensor where name = 'Free Wifi')
```

So at this point Sally uses an iPhone 5 and Frank uses a Nexus 5. Starbucks can be identified by the WiFi SSID 'Free Wifi' and the Commons Building has a BLE iBeacon. Frank used to be in the Commons, but has since moved to Starbucks. He is there currently.

Let's ask some common questions.

Which Locality represents Frank's current location?
```
select name from (select expand( out('Uses').in('Carried') where current=False ) from User where name = 'Frank') where current = True
Where is Frank?
```

But where IS Frank?
```
select name from (select expand(out('Sensed').out('Identifies')) from (select expand(out('Uses').in('Carried')) from User where name = 'Frank') where current=True)
```

Where has Frank visited?
```
select name from (select expand(out('Sensed').out('Identifies')) from (select expand(out('Uses').in('Carried')) from User where name = 'Frank') where current=False)
```

Who is at Starbucks?
```
select name from (select expand(out('Carried').in('Uses')) where current=True from (select expand(in('Identifies').in('Sensed') from Location where name = 'Starbucks'))
```

Which shows only Frank hanging out. Let's add some more data to highlight this operation.
```
create vertex User set name = 'Tommy'
create vertex User set name = 'Veronica'

create vertex Device set name = 'Nexus 7', type = 'Tablet'
create vertex Device set name = 'Win7 Laptop', type = 'Laptop PC'

create edge Uses from (select from User where name = 'Tommy') to (select from Device where name = 'Nexus 7')
create edge Uses from (select from User where name = 'Veronica') to (select from Device where name = 'Win7 Laptop')

create vertex Locality set name = 'Current Location of Tommy', current=True
create edge Carried from (select from Locality where name = 'Current Location of Tommy') to (select from Device where name = 'Nexus 7')
create edge Sensed from (select from Locality where name = 'Current Location of Tommy') to (select from Sensor where name = 'Free Wifi')

create vertex Locality set name = 'Current Location of Veronica', current=True
create edge Carried from (select from Locality where name = 'Current Location of Veronica') to (select from Device where name = 'Win7 Laptop')
create edge Sensed from (select from Locality where name = 'Current Location of Veronica') to (select from Sensor where name = 'Free Wifi')

```