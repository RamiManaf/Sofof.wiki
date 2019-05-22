# Bind
use _Bind_ executable command to bind objects to a specific binding name. The binding name could be in any text that don't contain any of the signs between the parentheses ( \ | / * : > < ). The binded objects should use the _java.io.Serializable_ interface and have a static field with the type long and the name serialVersionUID that could have a value of any random number.
للأمر Bind بانيان, أحدهما يستقبل المعامل المتسلسل Varargs Object, والباني الثّاني يستقبل قائمةً كمعامل List, وهذه الطّرق المختلفة مهمّتها الأساسية ربط الكائنات الممرّرة, ولربط الكائنات باسم ربطٍ معيّنٍ يجب استخدام الدّالّة to والّتي تستقبل String الّتي تمثّل اسم الرّبط, وهذا مثالٌ يبيّن ربط نصٍّ باسم الرّبط المنشورات:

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
            sess.execute(new Bind("قاعدة بيانات صفوف رائعة").to("المنشورات"));
        }
    }
}
```
<p dir="rtl">
تسمح قاعدة بيانات صفوف بعدم تعيين اسم ربطٍ, وعندها سيكون اسم الرّبط SofofNoName ويعتبر هذا الاسم من أسماء الرّبط المحجوزة, ويكون اسم الرّبط هو بلا اسم عندما تكون قيمته هي ألّا قيمة أو عندما يتكوّن من المسافات فقط.

