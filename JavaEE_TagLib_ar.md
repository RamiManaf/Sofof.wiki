# مكتبة الوسوم
<p dir="rtl">
توفر صفوف مكتبة غنية بالأوامر الأساسية الخاصة بها والتي ستسهل عليك عملك أثناء برمجة الموقع, لكن قبل البدء باستخدام هذه الوسوم عليك التأكد من <a href="https://github.com/RamiManaf/Sofof/wiki/JavaEE_Starting_Sofof_ar">إعداد وتشغيل قاعدة البيانات</a> من خلال ملف sofof.xml بالإضافة لإعداد الجلسات وتسميتها.

## تحميل مكتبة الوسوم
<p dir="rtl">
لتحميل مكتبة الوسوم يكفي إدراج الوسم التالي:

```jsp
<%@taglib  prefix="sofof" uri="http://sofof.org"%>
```

## استخدام الوسوم
<p dir="rtl">
عند كتابة وسم أي أمر أو مجموعة أوامر عليك إحاطتهم الوسم session, ويقوم هذا الوسم بتحديد الجلسة التي ستنفذ عليها الأوامر, ولهذا الوسم طريقتين في العمل:
<ul dir="rtl">
<li> أن يتم تمرير جميع بيانات الاتصال host, port, username, password, وحينها يقوم الوسم بإنشاء جلسة جديدة.
<li>تمرير اسم الجلسة name الذي تم تحديده في ملف sofof.xml
</ul>

## مثال جامع لاستخدام بعض الوسوم
```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@page import="sy.lib.AutoLoad"%>
<%@taglib  prefix="sofof" uri="http://sofof.org"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>JSP Page</title>
    </head>
    <body>
        <sofof:session name="main">
            <sofof:unbind clazz="<%=String.class%>"/>
            <sofof:bind object="<%="Hello JSP from Sofof!"%>"/>
            <sofof:select clazz="<%=String.class%>" var="list"/>
        </sofof:session>
        <c:forEach items="${list}" var="obj">
            <h3>${obj}</h3><br/>
        </c:forEach>
    </body>
</html>
<!-- result :
Hello JSP from Sofof!
```