ProxStor Location is a simple POJO

[Location.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-webapp/src/main/java/com/giannoules/proxstor/location/Location.java)

```java
@XmlRootElement
    public class Device {
    private String devId;
    private String description;

    ... // getters, setters, and constructors
}
```

With an example JSON representation as follows:

```json
{
   "devId": "1",
   "description" : "Samsung Galaxy S 5"
}
```