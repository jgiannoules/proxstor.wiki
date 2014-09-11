ProxStor User is a simple POJO

[User.java](https://github.com/jgiannoules/proxstor/blob/master/src/proxstor-connection/src/main/java/com/giannoules/proxstor/api/User.java)

```java
@XmlRootElement
public class User {
    public String userId;
    public String firstName;
    public String lastName;
    public String email;
    
    ... // getters, setters, and constructors
}
```

With an example JSON representation as follows:

```json
{
   "userId":"123456", 
   "firstName":"Davy", 
   "lastName":"Crockett", 
   "email":"dcrockett@nospam.net"
}
```