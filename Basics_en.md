# Database usage life cycle:
After downloading the jar file you have to add it to the classpath. Then you can use it to create, run and execute commands on the database.
Sofof follow the same life cycle as any other database (Look at the figure).
![Database life cycle](https://github.com/RamiManaf/Sofof/wiki/images/life_cycle.jpg)
## Create A Database
The database is presented by the class _Database_ in the package _org.sofof_. Using this class you can create a new database by calling the static method `public static boolean createDatabase(File db)`. If the _db_ file exists the method will return false. Else it will return true and create a new database. This method will throw an IOException when there is a problem while creating database files.
```java
import java.io.File;
import org.sofof.SofofException;
import org.sofof.Database;

public class CreateDatabase{
	public static void main(String[] args){
		try{
			Database.createDatabase(new File("C:/Users/LENOVO PC/Desktop/sofofDB"));
		}catch(SofofException ex){
			System.err.println(ex.getMessage());
		}
	}
}
```
When you try to open the folder sofofDB you will find this:
![](https://github.com/RamiManaf/Sofof/wiki/images/sofof_db.jpg)
The binds file contains configurations and information about the database.

## Sofof Server
This class is found in the package _org.sofof_ and it's the real engine for the database. It's a Thread and it has two constructors. The first has no parameters and the second have two parameters the database folder and the port to listen to on the computer. You can start up the server by the method `startUp()` which will throw a _SofofException_ when there is a problem in the IO. This is a simple example of how to start up a server on a certain database.
```java
import java.io.File;
import org.sofof.Server;
import org.sofof.SofofException;

public class ServerStartUp{
	public static void main(String[] args) throws SofofException{
		Server server = new Server(new File("C:/Users/LENOVO PC/Desktop/sofofDB"), 6969);
		server.startUp();
	}
}
```
When you try to start up the server it will read the database configurations from the database folder. Then it will listen to the passed port which is in this cause 6969. As will the Server is a Thread it's configured to be a daemon thread and it will shut down automatically when all threads that aren't daemon. To prevent this you can use the method `setDaemon()` and pass the parameter false to it so it won't close until you shut down the server using the method `shutDown()` else your program won't stop and will work in the background.

### Authentication System:
Sofof have an authentication system that is prepared each time you want to start the server. This system composed of users which presented by the class _User_ from the package _org.sofof.permission_. It define the user by a username and a password. You can assign the username and the password by creating a new _User_ instance with the only constructor in the class. after that you have to add that instance to the users list in the server `getUsers().add()`. You can specify the permissions to the user by implementing the interface _SofofSecurityManager_. Then you should assign it as a _SecurityManager_ and the server will ask it before answering any command. It has two methods `checkExecutable(User, Executable)` and `checkQuery(User, Query)` that you will implement to write your own conditions on executing the commands and throwing _SecurityException_ when you want to prevent the user from executing or querying. This example will explain how to add a user to the server.
```java
import org.sofof.Server;
import org.sofof.SofofException;
import org.sofof.permission.User;
import java.io.File;

public class AdminUser{
	public static void main(String[] args) throws SofofException{
		Server server = new Server(new File("C:/Users/LENOVO PC/Desktop/sofofDB"), 6969);
		User rami = new User("rami", "manaf");
		server.getUsers().add(rami);
		server.startUp();
	}
}
```
## Sessions
After you have prepared the server ,add the users and start the server there is a final step to use the database. This step is starting a _Session_ which will open a connection with the server so you can send the commands for execution. You can start a session using the method `startSession` in the _Database_ instance. The _Database_ constructor has two parameters. The first one is the host that the server is working on (it could be an IP number or a domain name e.g: localhost, site.com, 127.32.44.1) and the second is the port that you have chose the server to listen on. After that you can call the method `startSession(User, boolean)` where the _User_ object is the user you want to log in with his name and the boolean is if you want to connect throw an SSL connection. If the user wasn't registered in the server the _startSession_ or there is no server listening on that host and port the method will throw an exception. Finally if you finished using the session object you have to close it through `close()` method.
```java
import org.sofof.Server;
import org.sofof.SofofException;
import org.sofof.Database;
import org.sofof.Session;
import org.sofof.permission.User;
import org.sofof.permission.AdminRule;
import java.io.File;

public class Login{
	public static void main(String[] args) thorws SofofException{
		Server server = new Server(new File("C:/Users/LENOVO PC/Desktop/sofofDB"), 6969);
		User rami = new User("rami", "manaf");
		server.getUsers().add(rami);
		server.startUp();
		Database db = new Database("localhost", 6969);
		Session session = db.startSession(new User("rami", "manaf"), false);
		session.close();
	}
}
```
## Commands
There is two types of commands _Executable_ and _Query_. The _Executable_ goal is to do processes that change the data in the database and the _Query_ goal is to read the stored data in the database. You can execute the _Executable_ through the method `execute(Executable)` on the _Session_ object and the method should return the int number of effected objects. You can query about objects through passing the _Query_ to the `query(Query)` method and it should return a list of the selected objects. the both _Query_ and _Executable_ implementations are presented under the package _org.sofof.command_.
Sofof depend on binding names with storing the data. The binding name is a name that you can link objects to it from many classes e.g: binding Student objects to a "students" binding name. There is no linkage between different binding names.

[Bind Command](https://github.com/RamiManaf/Sofof/wiki/Bind_en)

[Select Command](https://github.com/RamiManaf/Sofof/wiki/Select_en)

[Unbind Command](https://github.com/RamiManaf/Sofof/wiki/Unbind_en)

[Update Command](https://github.com/RamiManaf/Sofof/wiki/Update_en)

[Cupture Command](https://github.com/RamiManaf/Sofof/wiki/Capture_en)

[Transaction Command](https://github.com/RamiManaf/Sofof/wiki/Transactions_en)

### Executable Expression
The goal of using the executable expression is doning processes on the objects. You can call methods and fields and it's syntax is similar to Java. This is the executable expression rules:
* Always start with # symbol
* You can write the name of the fields and methods directly.
* If you want to return the value of the object without any effect don't write anything after the # symbol.
* You have to write two parentheses when you want to call a method after it's name wether the method have a parameters or not.
* If you want to call a method or get a value of a field on the returned value from calling another method or a field you can just write a dot "." then write the method or field name like Java.
* When calling a method you have to write the method parameters inside the parentheses just like in Java. After that you have to write a letter that specify the type of the parameter in the method defintion e.g: you can pass String to an Object parametered method. If you didn't write any one the default types int and float. This table will show the letters and their meanings.

|                                الشرح                               | الرمز |    الصفّ   |
|:------------------------------------------------------------------:|:-----:|:---------:|
|                    تحاط بإشارتي اقتباس مزدوجتين                    |   S   |   String  |
|                         تحاط بإشارتي اقتباس                        |   C   | Character |
|                                                                    |   I   |  Integer  |
|                    يجب أن تتواجد فاصلة عشرية (.)                   |   F   |   Float   |
|                              اسم الرّبط                             |   L   |    Long   |
|                              كائنات صفّ                             |   H   |   Short   |
|                              كائنات صفّ                             |   D   |   Double  |
|                              كائنات صفّ                             |   B   |    Byte   |
| يمكن كتابتها مع النص أو الحرف أو   الرقم أو الرقم بفاصلة عشرية فقط |   O   |   Object  |

If you want to pass the data as a primitive data you can write the previous letters in the small form e.g: for int type you have to write i.

تستخدم بعض الأوامر النّصّ التّنفيذيّ, ولكلٍّ طريقته الخاصّة في استخدامه, فمثلًا أمر التحديد يسمح بتمرير النّصّ التّنفيذيّ عن طريق الباني الثاني, والذي يستقبل صفًّا في المعامل الأوّل والنّصّ في المعامل الثّاني, ويقوم الأمر بتنفيذ النّصّ على جميع الكائنات التي تم اختيارها وسيعيد الناتج من تنفيذ النّصّ عليها, فمثلًا إذا قمنا بتخزين كائنات المدارس جميعها, وأردنا استدعاء مدراء جميع المدارس, حينها سنقوم بكتابة السطر التّالي:

```java
List directors = sess.query(new Select(School.class, "#getDirector()"));
```
[الشّروط](https://github.com/RamiManaf/Sofof/wiki/Conditions_ar)

[المُرَتبات](https://github.com/RamiManaf/Sofof/wiki/Sorting_ar)

## استخدام قاعدة بيانات محليّة
<p dir="rtl" markdown="1">
يمكنك استخدام الخادم دون فتح أي منفذ في الجهاز, وهي خدمة يوفرها الخادم لاستخدام قاعدة البيانات من خلال كائن الخادم مباشرة, ويتم ذلك عن طريق عدم تمرير قيمة المنفذ لكائن الخادم أو تمرير -1, وتتميز هذه الخدمة بعدم وجود نظام مستخدمين, وتمكنك من تنفيذ الأوامر من خلال الدالتين `execute` و `query`, ويجدر بالذكر أن الخادم سيمنع استخدام هاتين الدالتين في حال فتح منفذًا في الجهاز لإجبار المستخدم على استخدام نظام المستخدمين.