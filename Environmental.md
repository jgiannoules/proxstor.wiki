ProxStor Environmental is a simple POJO

[Environmental.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/Environmental.java)

```java
@XmlRootElement
public class Environmental {
    public String description;
    public EnvironmentalType type;
    public String typeIdentifier;
    public String environmentalId;

    ... // getters, setters, and constructors
}
```

Where EnvironmentalType ([EnvironmentalType.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/EnvironmentalType.java)) is

```java
public enum EnvironmentalType {
    NONE,
    UNKNOWN,
    WIFI_SSID,
    WIFI_BSSID,
    BT_UUID,
    BLE_UUID,
};
```

With an example JSON representation as follows:

```json
{
    "description":"SSID: guest-Wifi", 
    "type":"Wifi"
}
```