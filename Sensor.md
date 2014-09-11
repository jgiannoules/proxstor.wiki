ProxStor Sensor is a simple POJO

[Sensor.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/Sensor.java)

```java
@XmlRootElement
public class Sensor {
    public String description;
    public SensorType type;
    public String typeIdentifier;
    public String sensorId;

    ... // getters, setters, and constructors
}
```

Where SensorType ([SensorType.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/SensorType.java)) is

```java
public enum SensorType {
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