---
title: "العمل مع مستندات PDF في Qt"
linktitle: "ملفات PDF في Qt"
type: docs
weight: 40
url: /ar/cpp/work-with-pdf-documents-in-qt/
description: استخدم Qt و Aspose.PDF for C++ معًا لتحويل ملفات PDF من واجهة مستخدم Qt، ومعالجة ملفات PDF التي تم إنشاؤها بواسطة Qt لاحقًا، ومعاينة ملفات PDF التي أنشأتها Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "حوّل، وعالج، واعرض PDF في Qt باستخدام C++"
Abstract: "اختر مثال Qt لتحويل PDF الموجود، ومعالجة مستند تم إنشاؤه بواسطة QPdfWriter، أو عرض جدول PDF في QPdfView. راجع متطلبات بناء Linux المشتركة بين جميع المشاريع الثلاثة."
---

يمكن لـ Qt و Aspose.PDF for C++ العمل معًا في مشروع واحد مع تسليم بسيط. في المحول، يوفر Qt الواجهة الرسومية ويمرّر مسار الملف المحدد وتنسيق الإخراج إلى كود التحويل، الذي يستخدم Aspose.PDF. ينقل المثالان الآخران ملف PDF محفوظًا من إحدى المكتبتين إلى الأخرى.

## اختيار دليل

- [تحويل ملفات PDF في تطبيق Qt Widgets](/pdf/ar/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). اختر ملف PDF المصدر وتنسيق الإخراج في مربع حوار Qt، ثم استخدم Aspose.PDF لحفظ النتيجة كـ DOCX أو XLSX أو PDF/A-2b.
- [معالجة ملفات PDF التي ينشئها Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). أنشئ PDF باستخدام `QPdfWriter`، ثم استخدم Aspose.PDF لحفظ نسخ أرشيفية ومشفرة منفصلة.
- [عرض ملفات PDF في Qt](/pdf/ar/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). أنشئ جدول PDF من بيانات CSV باستخدام Aspose.PDF، ثم افتح الملف المحفوظ في عارض PDF الخاص بـ Qt.

## قبل البدء {#before-you-begin}

- استخدم Linux x86-64 مع glibc و libstdc++ متوافقين، وإصدار CMake 3.16 أو أحدث، ومُترجم C++17. تُشير مشاريع CMake النموذجية إلى مكتبات Linux المشتركة.
- قم بتثبيت إصدار Qt ووحدات التطوير المذكورة في دليلك. تم التحقق من أوامر البناء والتشغيل على Ubuntu 24.04 x86-64 باستخدام Qt 6.9.3، GCC 13.3، وCMake 3.28.
- لـ تثبيت Qt مستقل، اضبط `CMAKE_PREFIX_PATH` إلى دليل حزمة Qt قبل تشغيل CMake. على سبيل المثال، استخدم `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` واستبدل مسار التثبيت الخاص بك.
- قم بتثبيت مكتبات تطوير OpenGL لسطح المكتب (`libgl-dev` على Ubuntu 24.04) لحزمة Qt التي تم اختبارها. يحتاج المحول والعارض أيضًا إلى جلسة رسومية والاعتمادات المطلوبة لمكوّن منصة Qt الخاص به. بالنسبة لـ X11، تشمل هذه الاعتمادات `libxcb-cursor0` و`libxcb-shape0` على Ubuntu 24.04. [متطلبات Qt لنظام Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- ابدأ من الدليل الجذر لمشروع العينة المسمى. احتفظ بملفات الرأس Aspose.PDF ورؤوس زمن تشغيل CodePorting تحت `include/` والاثنين من مكتبات SDK المشتركة تحت `lib/`. تشمل أهداف العينة كلا دليلَي الرؤوس وتقوم بتعيين مسار RPATH للبناء بحيث يمكن للملفات التنفيذية العثور على المكتبات المشتركة.
