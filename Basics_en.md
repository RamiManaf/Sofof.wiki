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
After you have prepared the server ,add the users and start the server there is a final step to use the database. This step is starting a _Session_ which will open a connection with the server so you can send the commands for execution. You can start a session using the method `startSession` in the _Database_ instance. The _Database_ constructor has two parameters. The first one is the host that the server is working on and the second is the port that you have chose the server to listen on. The host parameter could be a =n IP number or a domain name.
بعد إعداد الخادم وإضافة المستخدمين إليه ثمّ تشغيله لم يتبقّى لنا إلّا خطوةٌ واحدةٌ لاستخدام قاعدة البيانات, وتتمثّل هذه الخطوة بفتح اتصالٍ مع الخادم بحيث يتمّ إرسال الأوامر إلى الخادم لتنفيذها, ويسمى هذا الاتصال بالجلسة Session والّتي توجد في الحزمة org.sofof, ولبدء جلسةٍ علينا إنشاء كائن قاعدة بياناتٍ Database ثمّ تنفيذ الدّالّة startSession, ولإنشاء كائن قاعدة بياناتٍ جديدٍ علينا تمرير معاملين, أوّلهما عنوان المضيف, وثانيهما رقم المنفذ, ويمثّل عنوان مضيف قاعدة البيانات عنوان الشّبكة الخاصّ به, فمثلًا يمكن للعنوان أن يكون نطاق الخادم site.com, أو عنوان بروتوكول الشّبكة IP كما في مواقع الويب أو الشّبكات المحلّيّة, أو قد يكون localhost إذا كان الخادم يعمل على نفس الجهاز, أمّا رقم المنفذ فيجب أن يكون نَفسه رقم المنفذ الّذي يعمل عليه الخادم, وبعد إنشاء كائن قاعدة البيانات يجب تنفيذ الدّالّة startSession الّتي تطلب معاملين, أوّلهما هو المستخدم الذي سيتمّ تسجيل الدخول عبره, فإن كان المستخدم غير مسجلٍ عند الخادم ستُطلق الدّالّة الاستثناء SofofException, أمّا الثّاني فهو عن هل سيكون الاتصال بقاعدة البيانات من طبقة الاتصالات المحميّة SSL أم لا, وهناك دالّةٌ أخرى تطلب المستخدم فقط ولن يكون الاتّصال في تلك الحالة من طبقة الاتصالات المحميّة , وبما أنّ الجلسة هي عبارةٌ عن اتّصالٍ مفتوحٍ فيجب إغلاقها بعد الانتهاء من استخدامها عبر الدّالة close, ويمكن فتح الجلسة داخل try-with-resource, وهذا مثالٌ يشرح ذلك:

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
## رابعًا: تنفيذ الأوامر
<p dir="rtl" markdown="1">
تقسّم الأوامر في صفوف إلى تنفيذيّةٍ Executable واستعلاميّةٍ Query, أمّا التنفيذيّة فمُهمّتها القيام بالعمليّات على الكائنات في قاعدة البيانات, والاستعلاميّة تقوم بالاستعلام عن الكائنات في قاعدة البيانات, ويتمّ تنفيذ الأوامر على قاعدة البيانات من خلال الجلسة, فلتنفيذ أمرٍ تنفيذيٍّ نقوم بتمريره إلى الدالة execute الموجودة في كائن الجلسة والّتي تعيد عدد الكائنات المُتأثّرة بالأمر, أما للاستعلام عن البيانات فنقوم بتمرير الاستعلام إلى الدّالّة query والّتي تعيد قائمةً بالكائنات المُستعلم عنها, وتوجد الأوامر في الحزمة org.sofof.command.
تعتمد صفوف على أسماء الرّبط في تخزين البيانات, واسم الرّبط هو اسم تربط الكائنات فيه, ويمكن تخزين كائنات أكثر من صفٍّ في نفس اسم الرّبط, ولكي أقرّبها أكثر يمكنني أن أشبّه اسم الرّبط بالجدول في قواعد بيانات SQL, أمّا الأعمدة فتتمثّل في الصّفوف Classes المختلفة المخزّنة في نفس اسم الرّبط.

|           | قاعدة البيانات |           |
|-----------|----------------|-----------|
| اسم الرّبط | اسم الرّبط      | اسم الرّبط |
| كائنات صفّ | كائنات صفّ      | كائنات صفّ |
| كائنات صفّ | كائنات صفّ      | كائنات صفّ |
| كائنات صفّ | كائنات صفّ      | كائنات صفّ |

[الأمر ربط](https://github.com/RamiManaf/Sofof/wiki/Bind_ar)

[الأمر تحديد](https://github.com/RamiManaf/Sofof/wiki/Select_ar)

[الأمر إلغاء الربط](https://github.com/RamiManaf/Sofof/wiki/Unbind_ar)

[الأمر تحديث](https://github.com/RamiManaf/Sofof/wiki/Update_ar)

[الأمر التقاط](https://github.com/RamiManaf/Sofof/wiki/Capture_ar)

[الانتقالات](https://github.com/RamiManaf/Sofof/wiki/Transactions_ar)

### النصّ التّنفيذيّ
<p dir="rtl">
تتلخّص مهمة النصّ التّنفيذيّ في أنّه يقوم بالعمليّات على الكائنات, إذ يمكنك تنفيذ الدّوالّ واستدعاء الحقول, ويتمّ استخدامه مثلما يتمّ استخدام لغة جافا, وهذه قواعد استخدامه:

* يجب أن يبدأ أيّ نصٍّ تنفيذيٍّ بالرمز #.
* يمكن كتابة أسماء الدّوالّ والحقول مباشرة.
* إذا أردت أن تعيد نفس الكائن بدون تنفيذ أي دالة أو استدعاء أي حقل عليه فلا تكتب بعد رمز # أيّ شيءٍ.
* يشترط كتابة القوسين في حال كتابة اسم دالّةٍ سواءً أكان للدالّة معاملاتٌ أم لا.
* إذا أردت تنفيذ دالّةٍ أو استدعاء حقلٍ من الكائن الناتج عن تنفيذ دالّةٍ أو من الحقل المستدعى سابقًا فيكفي كتابة نقطةٍ يتبعها اسم الحقل أو الدّالّة (كما في لغة جافا).
* عند استدعاء دالّةٍ بمعاملاتٍ فيجب وضع لواحق بحسب معاملات الدّالّة, فقد تحتاج لتمرير نصٍّ كنصٍّ, وقد تطلب الدّالّة كائنًا كمعاملٍ فتمرّره على شكل نص أو رقم, لذلك يجب الالتزام بما تطلبه الدّالّة من معاملاتٍ أثناء كتابة اللواحق, وفي حال لم تتم كتابة لاحقة فسيتمّ استخدام أنواع البيانات الافتراضيّة int وfloat للأعداد الّتي تحوي فاصلةً, وهذه هي كلّ لاحقةٍ ونوع البيانات الذي يقابلها.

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

<p dir="rtl">
إذا كنت تريد تمرير البيانات كبيانات بدائية فيجب كتابة اللاحقة بالأحرف الصغيرة, مثلًا لتمرير int فيجب عليك كتابة اللاحقة I وهكذا.
تستخدم بعض الأوامر النّصّ التّنفيذيّ, ولكلٍّ طريقته الخاصّة في استخدامه, فمثلًا أمر التحديد يسمح بتمرير النّصّ التّنفيذيّ عن طريق الباني الثاني, والذي يستقبل صفًّا في المعامل الأوّل والنّصّ في المعامل الثّاني, ويقوم الأمر بتنفيذ النّصّ على جميع الكائنات التي تم اختيارها وسيعيد الناتج من تنفيذ النّصّ عليها, فمثلًا إذا قمنا بتخزين كائنات المدارس جميعها, وأردنا استدعاء مدراء جميع المدارس, حينها سنقوم بكتابة السطر التّالي:

```java
List directors = sess.query(new Select(School.class, "#getDirector()"));
```
[الشّروط](https://github.com/RamiManaf/Sofof/wiki/Conditions_ar)

[المُرَتبات](https://github.com/RamiManaf/Sofof/wiki/Sorting_ar)

## استخدام قاعدة بيانات محليّة
<p dir="rtl" markdown="1">
يمكنك استخدام الخادم دون فتح أي منفذ في الجهاز, وهي خدمة يوفرها الخادم لاستخدام قاعدة البيانات من خلال كائن الخادم مباشرة, ويتم ذلك عن طريق عدم تمرير قيمة المنفذ لكائن الخادم أو تمرير -1, وتتميز هذه الخدمة بعدم وجود نظام مستخدمين, وتمكنك من تنفيذ الأوامر من خلال الدالتين `execute` و `query`, ويجدر بالذكر أن الخادم سيمنع استخدام هاتين الدالتين في حال فتح منفذًا في الجهاز لإجبار المستخدم على استخدام نظام المستخدمين.