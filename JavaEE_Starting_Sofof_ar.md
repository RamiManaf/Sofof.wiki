# تشغيل صفوف
<p dir="rtl">
 يقوم هذا المشغل بتشغيل الخادم بعد أن يتم ضبط ملف الweb.xml لتشغيل هذا خويدم,
 ويتم تمرير الإعدادات الخاصة بالخادم من خلال الملف أيضا.

```xml
<servlet-name>Sofof Server</servlet-name>
    <servlet-class>org.sofof.servlet.SofofServlet</servlet-class>
    <load-on-startup>0</load-on-startup>
    <init-param>
        <param-name>path</param-name>
        <param-value>db</param-value>
    </init-param>
    <init-param>
        <param-name>port</param-name>
        <param-value>6969</param-value>
    </init-param>
    <init-param>
        <param-name>ssl</param-name>
        <param-value>false</param-value>
    </init-param>
    <init-param>
        <param-name>configureServer</param-name>
        <param-value>false</param-value>
    </init-param>
    <init-param>
        <param-name>configureSession</param-name>
        <param-value>false</param-value>
    </init-param>
</servlet>
```

<p dir="rtl">
وظيفة إعداد الخادم configureServer هي تنفيذ دالة configure على الخادم
ووظيفة إعداد الجلسات configureSession هي تنفيذ الدالة الإستاتيكية configure على قاعدة البيانات لإعداد الجلسات
يمكنك إلقاء نظرة على <a href="https://github.com/RamiManaf/Sofof/wiki/Tools_ar#%D9%85%D9%84%D9%81%D9%91%D8%A7%D8%AA-xml">إعداد صفوف باستخدام ملف XML</a>