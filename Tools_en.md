# Sofof Tools
These tools will help you to use sofof easier.
## XML Configurations
To prepare the database manually you have to configure the server and start it then open a session to use it. You have to write that code every time you want to use Sofof in a project. To do all that processes sofof offers the ability to write that configuration in an XML file. You can add users to the server, create a database, configure and start sessions. I will explain that in an XML file that uses all the features.

```xml
<sofof
    xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
    xmlns='http://sofof.org/xsd'>
    <server port="6969" ssl="true">
        <database path="data" name="sofof-database"/>
        <users>
            <user name="Rami" password="password"/>
            <user name="Nadeem" password="secrete123"/>
        </users>
    </server>
    <sessions>
        <session name="web" host="website.org" port="7647">
            <user name="supervisor" password="*%55554@"/>
        </session>
        <session name="local" host=”localhost” port="6969">
            <user name="Rami" password="password"/>
      </session>
    </sessions>
</sofof>
```

The XML file is composed of the root node sofof which have some XML settings that you have to write it. The root node has two children. The server node represents the _Server_ configurations and the sessions node represents the _Session_s configurations. You can load the server configuration using the method configure and load the sessions configuration using the static method configure on the _Database_ and it will load the configured sessions. As you can see in the previous code each session has a name. You can get the configured session using the static method `getSession(String)` after passing the session name you have assigned to it in the XML file. This method will return null when there is no session with the passed name. This example shows how to configure the server and the database:

```java
new Server().configure().startUp();
Database.configure();
Session local = Database.getSession("local");
```

## مشغّل صفوف
<p dir="rtl">
كما في قواعد البيانات الأخرى فلصفوف مشغّلٌ أيضًا, ويمكن تشغيله من ملف jar الخاص بصفوف مباشرة, وذلك عبر تشغيله من موجّه الأوامر( CMD في Windows مثلًا), وستكون النتيجة كالتّالي:

![مشغل صفوف](https://github.com/RamiManaf/Sofof/wiki/images/sofof_runner.jpg)

<p dir="rtl">
كما هو واضحٌ من الصورة يمكنك تنفيذ أوامر قاعدة البيانات الأساسيّة, وذلك عن طريق استخدام الأوامر التي طُبعت على شاشة موجّه الأوامر, لكن بالإضافة للأوامر الأساسيّة فللأمرين startServer وstartSession خاصيّة مختلفة, فيمكنك بعد كتابة المعاملات الضروريّة لأحدهما (والتي يمكن عرضها من خلال كتابة اسم الأمر متبوعا بأمر إظهار التعليمات -h) تنفيذ الأوامر باستخدام لغة JavaScript, فعند تنفيذ الأمر startServer سيتم تعيين متغيّرٍ بالاسم server يحوي كائن Server الّذي تمّ إنشاؤه من الأمر startServer لكي تستطيع إضافة المستخدمين له ثمّ تشغيله, وكذلك الأمر بالنّسبة للأمر startSession الّذي يعيّن الكائن session.

<p dir="rtl">
يمكنك الاطلاع أيضًا على 

[عارض صفوف](https://github.com/RamiManaf/Ared-Sofof)