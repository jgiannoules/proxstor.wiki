ProxStor DEvice is a simple POJO

[Device.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-webapp/src/main/java/com/giannoules/proxstor/device/Device.java)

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
   "devId": "1", <!-- optional - use when updating a device -->
   "description" : "Samsung Galaxy S 5.5"
}
```