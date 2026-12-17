---
title: العمل مع مستندات PDF في Qt
linktitle: العمل مع ملفات PDF في Qt
type: docs
weight: 40
url: /ar/cpp/work-with-pdf-documents-in-qt/
description: استخدم Qt و Aspose.PDF for C++ معًا لتحويل ملفات PDF من واجهة مستخدم Qt، ومعالجة ملفات PDF التي تم إنشاؤها بواسطة Qt لاحقًا، ومعاينة ملفات PDF التي أنشأتها Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

يمكن لـ Qt و Aspose.PDF for C++ العمل معًا في مشروع واحد مع تسليم بسيط. في المحول، يوفر Qt الواجهة الرسومية ويمرّر مسار الملف المحدد وتنسيق الإخراج إلى كود التحويل، الذي يستخدم Aspose.PDF. ينقل المثالان الآخران ملف PDF محفوظًا من إحدى المكتبتين إلى الأخرى.

## اختيار الدليل

- [تحويل ملفات PDF في تطبيق Qt Widgets](/pdf/ar/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). اختر ملف PDF المصدر وتنسيق الإخراج في مربع حوار Qt، ثم استخدم Aspose.PDF لحفظ النتيجة كـ DOCX أو XLSX أو PDF/A-2b.
- [معالجة PDF تم إنشاؤه بواسطة Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). أنشئ PDF باستخدام `QPdfWriter`، ثم استخدم Aspose.PDF لحفظ نسخ أرشيفية ومشفرة منفصلة.
- [عرض PDF تم إنشاؤه في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). أنشئ جدول PDF من بيانات CSV باستخدام Aspose.PDF، ثم افتح الملف المحفوظ في عارض PDF الخاص بـ Qt.

## قبل البدء {#before-you-begin}

- استخدم Linux x86-64 مع وقت تشغيل glibc و libstdc++ متوافقين، CMake 3.16 أو أحدث، ومترجم C++17. تُشير مشاريع CMake النموذجية إلى مكتبات Linux المشتركة.
- قم بتثبيت نسخة Qt ووحدات التطوير المذكورة في دليل الاستخدام الخاص بك. تم التحقق من أوامر البناء والتنفيذ على Ubuntu 24.04 x86-64 باستخدام Qt 6.9.3، GCC 13.3، و CMake 3.28.
- لتثبيت Qt منفصل، عيّن `CMAKE_PREFIX_PATH` إلى دليل مجموعة أدوات Qt قبل تشغيل CMake. على سبيل المثال، استخدم `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` واستبدل مسار التثبيت الخاص بك.
- قم بتثبيت مكتبات تطوير OpenGL لسطح المكتب (`libgl-dev` على Ubuntu 24.04) لطقم Qt الذي تم اختباره. يحتاج المحول وعارض PDF أيضًا إلى جلسة رسومية والاعتمادات الخاصة بملحق منصة Qt. بالنسبة إلى X11، تشمل تلك الاعتمادات `libxcb-cursor0` و`libxcb-shape0` على Ubuntu 24.04. [متطلبات Qt لنظام Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- ابدأ من دليل الجذر لمشروع العينة المسمى. احتفظ برؤوس Aspose.PDF ورؤوس تشغيل CodePorting تحت `include/` ومكتبتين مشتركين من SDK تحت `lib/`. تستهدف العينة كلا دليلَي الرؤوس وتحدد RPATH للبناء حتى تتمكن البرامج القابلة للتنفيذ من العثور على المكتبات المشتركة.
