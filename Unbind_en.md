# Unbind Executable Command
This command will help you when you want to delete objects. This class has three constructors. The first one has a _Class_ varargs parameter and when you pass any class to it, it will remove all the instance from that class that is bound to the specified binding name (specify the binding name using `from()`). The second one has an _Object_ varargs parameter which will receive the objects that you want to remove it from the database (all the objects should be from the same class), but be careful when you try to do this because the command will check the equality using the `equal(Object)` method. The third one is the same as the second one but receives objects as a _List_. This example will show you how to use this command:
```java
import org.sofof.command.Unbind;
import org.sofof.permission.User;
import java.io.File;
import java.util.Arrays;

public class Unbinding {
    public static void main(String[] args) throws SofofException {
        Database.createDatabase(new File("sofof"));
       Server s = new Server(new File("sofof"), 6969, false);
   s.getUsers().add(new User("rami", "secret"));
   s.startUp();
        Session sess = new Database("localhost", 6969).startSession(new User("rami", "secret"), false);
        sess.execute(new Unbind(String.class));//remove all the String objects from the default binding name
        sess.execute(new Unbind("Rami").from("Memberes"));
        sess.execute(new Unbind(Arrays.asList("Apple", "Orange")).from("Food_List"));
    }
}
```