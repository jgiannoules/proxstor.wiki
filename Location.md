ProxStor Location is a simple POJO

[Location.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-webapp/src/main/java/com/giannoules/proxstor/location/Location.java)

```java
    @XmlRootElement
    public class Location {
        public String locId;
        public String description;

        ... // getters, setters, and constructors
}
```

With an example JSON representation as follows:

```json
{
   "locId": "1",
   "description" : "Sam's Arcade Mania"
}
```