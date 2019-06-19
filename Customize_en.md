# Sofof Customization
It's useful to use customized classes in Sofof. But be careful when using these classes with a remote database server, that server should have the same class in its classpath.
## Customized Commands
If you want to create your own commands you should know how the server works before and this depends primarily on your view of the database and how it works. Sofof isn't a set of ready commands that the server will execute it, but a framework for executing the commands regardless of its source and how it works which allow anyone to write his own commands that he will use it in the field he wants (big data analysis, writing logs, sharing data, etc). The server depends primarily on the two interfaces _ListInputStream_ and _ListOutputStream_. The interfaces role is very like the role of the two commands _Bind_ and _Select_. The server will pass its implementation to both interfaces to the execute method on the executable command which allows the command to read and write to the database and will pass the _ListInputStream_ to the read method on the query which allows the query to just read from the database. The _ListOutputStream_ has a write method to write the lists to the database by passing the list object, the binding name and the _Class_ object of the objects you want to write (in the list). When you call that method it will write the new objects on the old ones that have the same binding name and _Class_. The _ListInputStream_ can read the stored objects using the read method by passing the binding name and the _Class_ that it will read its instances.
What happens when there is more than command sent to the default sofof server is important to you to be more careful when you build your own commands. The server will run the commands just after receiving them. If there are two queries that read from the same _Class_ and the same binding name the server will allow them to read. If there is an executable command the server will not run any other command (query or executable command) until the current one finishes. This is because the executable command can read and write to more than one _Class_ instances that are binding to a specific binding name (this is the smallest unit of the database) and that requires the database to be stable until the executable command finishes executing. Because of that, you shouldn't write a long executing command. This following example will show you a simple executable command that will remove all the passed classes objects that are bound to the passed binding name:

```java
import org.sofof.command.Executable;
import org.sofof.ListInputStream;
import org.sofof.ListOutputStream;

public class Format implements Executable {

    private String bind;
    private Class[] classes;

    public Example(String bind, Class... classes) {
        this.bind = bind;
        this.classes = classes;
    }

    @Override
    public int execute(ListInputStream in, ListOutputStream out) throws SofofException {
        int affected = 0;
        for (Class clazz : classes) {
            affected +=in.read(bind, clazz).size();
            out.write(new LinkedList(), bind, clazz);
        }
        return affected;
    }

}
```

In the previous example, it's preferred to return the number of affected objects in the execute method. For the following example you will see a query that calculates the average of each student and returns it in a list of hashmaps:

```java
import org.sofof.command.Operation;
import example.Student;
import example.Marks;
import org.sofof.command.Query;
import org.sofof.command.Select;
import org.sofof.command.condition.ObjectCondition;
import java.util.HashMap;
import java.util.LinkedList;
import java.util.List;

class AVG implements Query{

    @Override
    public List query(ListInputStream in) throws SofofException {
        List students = in.read("students", Student.class);
        LinkedList maps = new LinkedList();
        for(Student student : students){
            HashMap studentAverage = new HashMap();
            studentAverage.put("name", student.getName());
            List<Integer> marks = new Select(Mark.class, "#getMark()").from("marks").where(new ObjectCondition("#getName()", Operation.Equal, student.getName())).query(in);
            float sum = 0;
            for(int mark : marks){
                sum += mark;
            }
            studentAverage.put("avg", sum/marks.size());
            maps.add(studentAverage);
        }
        return maps;
    }
    
}
```
<p dir="rtl">
ما كان غير مألوفٍ لديك هو أنني نفّذت استعلامًا آخر داخل استعلامي بتمرير قارئ القوائم للدالّة query, وذلك طلبًا للسهولة والسّرعة, أمّا ما تبقى الآن فهو إضافة النّصّ التّنفيذيّ لأمرك, وهو بمنتهى السهولة, ويتمّ ذلك عبر الصّفّ ExpressionExecuter عبر الدّالّة الإستاتيكيّة execute, ومبدأ عمل النّصّ التّنفيذيّ هو تنفيذ النّصّ على كائن معيّنٍ يمرر للدالّة execute مع النّصّ التّنفيذيّ الذي سيُنفّذ على الكائن الممرر, وستعيد الدّالّة القيمة التي يعيدها تنفيذ النّصّ التّنفيذيّ على الكائن.
توفر النافذة ListOutputStream عدة دوال لكتابة الانتقالات Transaction, وهي startTransaction وتقوم هذه الدالة ببدء الانتقال, وفي حالة إطلاق أي استثناء يجب عليك تنفيذ الدالة rollback والتي ستقوم بإلغاء تأثير كل الأوامر السابقة, أما إن أردت تثبيت التغييرات التي أجريتها فعليك تنفيذ الدالة commit.

## تخصيص الشّروط
<p dir="rtl">
تعدّ عمليّة تخصيص الشّروط من أسهل العمليات وأمتعها, فصحيحٌ أنّ الشروط المتوافرة تكفي للاستخدام العادي لكن إنشاء الشّرط الخاص بك مطلبٌ مهمٌّ في حال بناء البرامج المعقّدة, ويعتمد الشّرط على دالّة واحدة تستقبل الكائن الّذي ستنفّذ عليه معايير الشّرط, وذلك الكائن هو الكائن المُستعلم عنه من قاعدة البيانات, والدالة هي check الّتي تعرّفها النافذة Condition, وتعيد تلك الدّالّة صحيحًا في حال انطبق الشّرط على الكائن وخاطئًا في حال لم ينطبق, وإن كنت تقوم ببناء أمرٍ فيمكنك إضافة خاصيّة إضافة الشروط لأوامرك, فبعد كتابة كود الأمر قم بتمرير الكائنات الّتي تناسب أمرك (قد يكونك أمرك استعلامًا كما في Select بحيث تكون الكائنات الّتي تجتاز الشّرط هي المُستعلم عنها, وقد يكون أمرك أمرًا تنفيذيًّا كما في Unbind بحيث تكون الكائنات الّتي تجتاز الشّرط هي الّتي سيتمّ إلغاء ربطها, أو غير ذلك من الحالات) واحدًا واحدًا إلى الدّالّة check التي ستنفّذها على الأمر الّذي مرّره المستخدم إلى أمرك, وبناءً على ما تعيده الدّالّة check قرر ماذا ستفعل بالكائن.

## تخصيص المُرتّبات
<p dir="rtl">
تخصيص المُرتبات هو أبسط العمليّات, فما هو إلا بضعة خطوات وستحظى بمُرتّبك الخاص, أوّل تلك الخطوات هي استخدام النافذة Sorter والّتي لها دالّةٌ وحيدةٌ وهي sort, وتستقبل هذه الدّالّة  القائمة الّتي سيتمّ ترتيبها, فما عليك إلا ترتيب تلك القائمة بالشّكل الّذي تريد.