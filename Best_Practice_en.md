# Best Practice
## Roles to Save Data Safely
These roles will facilitate your usage to the database and it's very important to follow them in writing any new class.

* Always implement the _java.io.Serializable_ interface.
* Always add the static final long serialVersionUID field with a random value.
* All your classes fields should implement the _Serializable_ interface.
* It's preferred to use JavaBeans roles in writing your class.
* If you have a field you don't want to save it write the keyword transient before it only if you didn't define the way that the object data should be written.
* Use a good structure for your classes to prevent writing the same code many times.
* Write all the operations you will need it in methods.
* It's preferred to define the way that your object data should be written (explained later in this page);
* Always implement the equals method because many commands depend on it.

The serializing mechanism in sofof is currently implemented using the serializing API from Java. That will let you use many features from that API.
The serializing starts with the checking of that the class or one of its parents implements the _Serializable_ interface. Then it will write all the fields that aren't final, transient or static. That was the default implementation to the serializing mechanism of any class but you can edit it to have your own serializing mechanism (preferred always). You can implement it for your class by writing the mechanism in `void writeObject(ObjectOutputStream)` method. Using the method parameter _ObjectOutputStream_ you can write your fields in a certain order by passing each of them to the suitable method of the _ObjectOutputStream_ parameter like writeInt, writeLong, writeUTF, writeObject. The writeObject method is used to serialize the class objects but you have to write the opposite mechanism to read the class fields **in the same order** in the `void readObject(ObjectInputStream)`.

If you didn't implement the reading and writing mechanisms you couldn't read the old serialized objects after editing the class (even if you have just written a new method and didn't edit the fields) and that will throw an exception. So, it's very important to implement your mechanism for any class you want to save it in sofof.

When you use the default mechanism or your mechanism in reading the object the constructor won't be called before creating the new instance that you have. So, it's important to know that all your default field values that are written in the constructor will not be applied to your fields.
This example will show you an ideal class that follows the previous roles:

```java
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
import java.util.Objects;

public class Student implements Serializable {

    private static final long serialVersionUID = 4702347432L;
    
    private String name;
    private int age;
    private String nationality;
    
    public Student(String name, int age, String nationality){
        this.nationality = nationality;
        this.age = age;
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public String getName() {
        return name;
    }

    public String getNationality() {
        return nationality;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void setNationality(String nationality) {
        this.nationality = nationality;
    }

    

    private void readObject(ObjectInputStream in) throws IOException {
        name = in.readUTF();
        age = in.readInt();
        nationality = in.readUTF();
    }

    private void writeObject(ObjectOutputStream out) throws IOException {
        out.writeUTF(name);
        out.writeInt(age);
        out.writeUTF(nationality);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }
        if (obj == null) {
            return false;
        }
        if (getClass() != obj.getClass()) {
            return false;
        }
        final Student other = (Student) obj;
        if (!Objects.equals(this.name, other.name)) {
            return false;
        }
        if (!Objects.equals(this.age, other.age)) {
            return false;
        }
        if (!Objects.equals(this.nationality, other.nationality)) {
            return false;
        }
        return true;
    }

}
```

<p dir="rtl">
إن لاحظت, فإن تسلسل كتابة عمليات الكتابة هو نفسه تسلسل عمليات القراءة في الدّالّتين readObject وwriteObject, وهذا الأمر ضروريٌ جدًا.

## خدعٌ وتحايلٌ
<p dir="rtl">
يمكنك التّحايل على بعض المشاكل الّتي قد تواجهك في المستقبل أثناء كتابة الصّفوف الّتي سيتمّ حفظها في قاعدة البيانات, وهذا شرحٌ لأهمّ تلك المشاكل:

### حفظ حقولٍ لا تستخدم النّافذة Serializable
<p dir="rtl">
عند بناء الصفوف المعقّدة ستجد أنّ أغلب حقولك لا تستخدم النّافذة Serializable, ويمكن التحايل على تلك المشكلة بتحديد طريقة كتابة وقراءة الكائن ثمّ استخراج البيانات الأساسيّة منه وحفظها, وعند القراءة فتقوم بقراءة البيانات الأساسيّة ثم تحويلها للكائن, فمثلًا خصائص JavaFX أو JavaFX Properties مثل SimpleStringProperty لا تستخدم النّافذة Serializable, ويمكن التحايل على ذلك الأمر في دالّتي قراءة وكتابة الكائن هكذا:

```java
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;
import javafx.beans.property.SimpleStringProperty;

public class Person implements Serializable {

    private static final long serialVersionUID = 8036435743L;
    
    private SimpleStringProperty name;

   public Person(){
      name = new SimpleStringProperty(this, "name", "");
   }
   
   private void writeObject(ObjectOutputStream out) throws IOException {
        out.writeUTF(name.getValue());
    }
          
     private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
        this.name = new SimpleStringProperty(this, "name", in.readUTF());
    }

}
```

### إضافة وحذف حقولٍ من الصّفّ
<p dir="rtl">
بعد إطلاق مشروعك ورغبتك بتحديث المشروع قد تحتاج لحذف أو إضافة حقل أو أكثر, مما سيتسبب في إطلاق استثناءات أثناء قراءة البيانات القديمة, لكن يمكن التحايل على ذلك إذا كنت قد حددت طرق القراءة والكتابة من البداية, ويتطلب فهم ذلك فهم سبب انطلاق تلك الاستثناءات, فعند حذف حقل ما مثلًا لن يظهر أيّ استثناء (طبعًا في حالة قد تمّ تحديد طرق القراءة والكتابة), لكنّ ذلك الأمر قد يحدث بعض الأخطاء مستقبلًا إن أُضيف مكانه أو بعده حقولٌ أخرى في دالتي القراءة والكتابة, لذلك لتفادي هذا الأمر يمكنك كتابة القيمة الافتراضية لذلك الحقل في دالة الكتابة مثلا: 0, نص فارغ, إلخ, وعند القراءة اقرأ قيمته لكن لا تضعها في أيّ متغيّر (أهملها), أمّا عند إضافة حقلٍ آخر فيجب وضعه في نهاية عمليات الكتابة في دالّة الكتابة, وفي نهاية عمليات القراءة في دالّة القراءة, لكن عندما يقرأ البرنامج البيانات القديمة سيضطر لقراءة الحقل الجديد الغير مسجلٍ, وعندها سيُطلق الاستثناء EOFException, وهذا الاستثناء يطلق عند محاولة القراءة بعدما انتهت البيانات, ولتفادي هذا الاستثناء يمكننا إحاطة جميع الحقول الجديدة بالتركيب try-catch بحيث تلتقط ذلك الاستثناء, ويمكنك في تركيب catch وضع قيم افتراضيّة للحقول الجديدة, وهكذا عندما تقوم دالّة القراءة بقراءة البيانات القديمة سيُطلق الاستثناء وسيتمّ إمساكه بحيث لا يتسبب بإيقاف البرنامج, وهذا مثالٌ على صفٍّ والصّفّ بعد تحديثه:

```java
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class User implements Serializable {

    private static final long serialVersionUID = 555646L;
    
    private String username;
    private String password;
    private String image;

    private void readObject(ObjectInputStream in) throws IOException {
        username = in.readUTF();
        password = in.readUTF();
        image = in.readUTF();
    }

    private void writeObject(ObjectOutputStream out) throws IOException {
        out.writeUTF(username);
        out.writeUTF(password);
        out.writeUTF(image);
    }
}
```

<p dir="rtl">
وهذا الصفّ بعد حذف الحقل image وإضافة الحقل nickname:

```java
import java.io.EOFException;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class User implements Serializable {

    private static final long serialVersionUID = 555646L;
    
    private String username;
    private String nickname;
    private String password;

    private void readObject(ObjectInputStream in) throws IOException {
        username = in.readUTF();
        password = in.readUTF();
        in.readUTF();
        try{
        nickname = in.readUTF();
        }catch(EOFException ex){}
    }

    private void writeObject(ObjectOutputStream out) throws IOException {
        out.writeUTF(username);
        out.writeUTF(password);
        out.writeUTF("");
        out.writeUTF(nickname);
    }
}
```