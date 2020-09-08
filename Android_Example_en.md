This is an example for how to use Sofof as a local database in Android:
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Server server = new Server(new File(getBaseContext().getFilesDir(), "db"), -1, false);
        try {
            server.createDatabase();
            server.startUp();
            server.execute(new Bind("hello android"));
            String result = server.query(new Select(String.class)).get(0).toString();
            Toast.makeText(getBaseContext(), result, Toast.LENGTH_LONG).show();
        }catch (Exception ex){
            Log.e("", ex.toString());
        }
    }
}
```