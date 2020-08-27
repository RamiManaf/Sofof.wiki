# Sofof Database
Sofof is an easy, portable, multi-users database for Java Se and EE developers
## Example
```java
import org.sofof.command.Bind;
import org.sofof.permission.User;
import java.io.File;

public class Binding {
    public static void main(String[] args) throws SofofException {
        Server s = new Server(new File("sofof"), 6969, false);
        s.createDatabase();
        s.getUsers().add(new User("rami", "secret"));
        s.startUp();
        try (Session sess = SessionManager.startSession("sofof:localhost:6969", new User("rami", "secret"), false)) {
            sess.execute(new Bind("Sofof database is great").to("posts"));
        }
    }
}
```

## Where to start?
To start using sofof database you can download it from  [here](https://github.com/RamiManaf/Sofof/releases/) and read the [documentation](https://github.com/RamiManaf/Sofof/wiki/Getting_Started_en)

```xml
<dependency>
  <groupId>io.github.ramimanaf</groupId>
  <artifactId>sofof</artifactId>
  <version>4.0.0</version>
</dependency>
```