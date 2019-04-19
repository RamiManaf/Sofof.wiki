# دورة حياة قاعدة البيانات:
<p dir="rtl" markdown="1">
بعد تنزيل قاعدة بيانات صفوف يجب عليك إضافتها إلى مسار الصّفوف ClassPath, بعدها يمكنك استخدامها لإنشاء, تشغيل, تنفيذ الأوامر على قواعد البيانات.
تتبع صفوف نهجًا كما في باقي قواعد البيانات لاستخدامها, وهذا ما يوضحه المخطّط في الأسفل:

![دورة حياة قاعدة البيانات](https://github.com/RamiManaf/Sofof/wiki/images/life_cycle.jpg)
## أوّلًا: إنشاء قاعدة البيانات
<p dir="rtl" markdown="1">
 يتمّ تمثيل قاعدة البيانات بالصّفّ Database في الحزمة org.sofof, ويمكن إنشاء قاعدة البيانات من خلال الدّالّة الإستاتيكيّة createDatabase والّتي تقبل ملفّ قاعدة البيانات غير المُنشأ كمعامل, وإن كان الملفّ الممرّر موجودًا بالفعل ستعيد الدّالّة القيمة خاطئ False ولن تقوم بعمل شيءٍ, أما في غير تلك الحالة فستعيد القيمة صحيح True وستقوم بإنشاء قاعدة البيانات, وفي حال حدوث أي خطأ إدخالٍ وإخراجٍ IO ستطلق الّدالّة الاستثناء SofofException. وهذا مثالٌ يبيّن ذلك:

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
<p dir="rtl" markdown="1">
وعند فتح المجلد sofofDB ستجد ما في الصورة التالية:
![](https://github.com/RamiManaf/Sofof/wiki/images/sofof-db.jpg)
يحتوي الملفّ binds على إعدادات قاعدة البيانات ومعلوماتٍ خاصةٍ بها.
## ثانيًا: خادم صفوف
<p dir="rtl" markdown="1">
يقوم خادم صفوف بتوفير خدمات قاعدة البيانات, ويُوجد في الحزمة org.sofof واسمه Server, وهو عبارةٌ عن Thread, وله بانيان, الأوّل بلا معاملاتٍ, والثّاني يطلب معاملين, أوّلهما هو مجلد قاعدة البيانات, والثاني هو رقم المنفذ الّذي سيستمع الخادم له, ويمكن تشغيل الخادم من خلال الدّالّة startUp والّتي قد تطلق الاستثناء SofofException إذا حدثت مشكلة إدخالٍ وإخراجٍ أثناء قراءة إعدادات قاعدة البيانات, وهذا مثالٌ يبين طريقة تشغيل الخادم:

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
<p dir="rtl" markdown="1">
عند تشغيل الخادم سيقوم بقراءة إعدادات قاعدة البيانات من مجلد قاعدة البيانات, ثم سيستمع إلى المنفذ الممرّر وهو في حالتنا هذه 6969, وبما أنّ الخادم هو Thread ويتمّ وضعه تلقائيًا في حالة الخفيّة Daemon فإنّ الخادم سيُغلق تلقائيًا عند إغلاق جميع الدّوالّ الّتي لا تحمل الصّفة Daemon, ولمنع ذلك يمكننا استخدام الدّالّة setDaemon وتمرير قيمة خاطئٍ لها, وعندها  لن يتمّ إغلاق الخادم تلقائيًا, لذلك يجب عليك عند الانتهاء من استخدام قاعدة البيانات إغلاق الخادم عبر الدالة shutdown وإلّا لن يُغلق البرنامج وسيعمل الخادم في خلفية.
### نظام المستخدمين:
<p dir="rtl" markdown="1">
لدى صفوف نظام إدارةٍ للمستخدمين يتمّ تعيينه في كلّ مرةٍ يتمّ تشغيل الخادم, ويتألف هذا النّظام من مستخدمين يُعبّر عنهم بالصّفّ User الموجود في الحزمة org.sofof.permission. يتعرّف نظام إدارة المستخدمين على المستخدم من خلال اسم المستخدم وكلمة المرور, ويتمّ تحديدهما من خلال باني الصّفّ User الوحيد الّذي يستقبل اسم المستخدم كمعاملٍ أوّلٍ وكلمة المرور كمعاملٍ ثانيٍ ثمّ يتمّ إضافته للخادم عبر الدالة getUsers().add(), ويكن تحديد صلاحيّات المستخدم عبر النّافذة SofofSecurityManager الّتي تُستخدم مع SecurityManager, وسيتمّ شرحها في فصلٍ كاملٍ لاحقًا , لكن يكفي حتى الآن معرفة أنّه سيُسمح للمستخدم بالقيام بجميع العمليات مادام لم يتمّ تحديد صلاحياته عبر SofofSecurityManager, وهذا مثالٌ يوضّح ما سبق:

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
## ثالثًا: الجلسات
<p dir="rtl" markdown="1">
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

[الأمر ربط](https://github.com/RamiManaf/Sofof/wiki/Bind)

[الأمر تحديد](https://github.com/RamiManaf/Sofof/wiki/Select)

[الأمر إلغاء الربط](https://github.com/RamiManaf/Sofof/wiki/Unbind)

[الأمر تحديث](https://github.com/RamiManaf/Sofof/wiki/Update)

[الأمر التقاط](https://github.com/RamiManaf/Sofof/wiki/Capture)