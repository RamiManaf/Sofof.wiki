# Bind
use _Bind_ executable command to bind objects to a specific binding name. The binding name could be in any text that doesn't contain any of the signs between the parentheses ( \ | / * : > < ). The bound objects should use the _java.io.Serializable_ interface and have a static field with the type long and the name serialVersionUID that could have a value of any random number. Bind command has two constructors. The first one has a varargs _Object_ parameter and the second one has a _List_ parameter. The command will bind the objects you have passed (not the list itself but the objects in it). You can specify the binding name by passing it to the `to(String)` method on the _Bind_ object. This is an example of binding a _String_ to the posts binding name:

```java
import org.sofof.command.Bind;
import org.sofof.permission.User;
import java.io.File; 

public class Binding {
    public static void main(String[] args) throws SofofException {
        Database.createDatabase(new File("sofof"));
        Server s = new Server(new File("sofof"), 6969, false);
        s.getUsers().add(new User("rami", "secret"));
        s.startUp();
        try (Session sess = new Database("localhost", 6969).startSession(new User("rami", "secret"), false)) {
            sess.execute(new Bind("Sofof database is too easy to use").to("posts"));
        }
    }
}
```
You have the ability to not specify a binding name and sofof will use SofofNoNamee as the default binding name. The default binding name will be used when you pass null or white spaces as a binding name.
