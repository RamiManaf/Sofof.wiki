# Select Query
Select is considered from the easiest commands that will enable you to query about bound objects in the database. You can execute this query on the session object by passing it throw the `query(Query)` method. The query method will return the selected objects by the _Select_ query. This command has two constructors. The first one has a _Class_ parameter that when executed will return any objects from the specified binding name that belong to the passed _Class_ as a _List_. You can specify the binding name by calling the `from(String)` method on the _Select_ object. The second constructor has two parameters. The first one is _Class_ and the second one is an executable expression _String_. The second constructor will execute the expression on all the selected objects and will return the result of that on a _List_. This example will show you how to use the _Select_ command:

```java
import org.sofof.command.Select;
import org.sofof.permission.User;
import java.io.File;

public class Selection {
    public static void main(String[] args) throws SofofException {
        Database.createDatabase(new File("sofof"));
        Server s = new Server(new File("sofof"), 6969, false);
        s.getUsers().add(new User("rami", "secret"));
        s.startUp();
        Session sess = new Database("localhost", 6969).startSession(new User("rami", "secret"), false);
        List<String> posts = sess.query(new Select(String.class).from("المنشورات"));
        for(String post : posts){
            System.out.println(post);
        }
    }
```