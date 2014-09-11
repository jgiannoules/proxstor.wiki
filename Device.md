ProxStor Device is a simple POJO

[Device.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/Device.java)

```java
@XmlRootElement
public class Device {
    private String devId;
    public String manufacturer;
    public String model;
    public String os;
    private String description;
    private String serialNum;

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