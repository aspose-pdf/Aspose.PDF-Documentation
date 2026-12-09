---
title: إنشاء ملف PDF Hello World بلغة C++
linktitle: مثال Hello World
type: docs
weight: 20
url: /ar/cpp/hello-world-example/
description: تعلم كيف تنشئ ملف PDF بلغة C++ باستخدام Aspose.PDF، وتضيف نصًا منسقًا “Hello, world!” عند إحداثيات دقيقة، ثم تحفظ المستند.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: مثال نص PDF خطوة بخطوة بلغة C++
Abstract: إنشاء صفحة PDF وإضافة TextFragment منسق عند إحداثيات صريحة باستخدام Aspose.PDF for C++. يطبق المثال خط Times New Roman بحجم 12 نقطة، نص أصفر، وخلفية زرقاء قبل حفظ المستند.
---

يوضح هذا البرنامج التعليمي كيفية إنشاء مستند PDF بلغة C++ باستخدام Aspose.PDF for C++. ينشئ المثال الكامل صفحة، ويضيف النص “Hello, world!” عند الإحداثيات (100, 600)، ويطبق خط Times New Roman بحجم 12 نقطة، ويحفظ النتيجة كملف PDF.

استخدم هذا المثال كنقطة انطلاق لإنشاء ملفات PDF في تطبيقات سطح المكتب، وحدة التحكم، والخوادم. كما يوضح سير العمل الأساسي لتحديد موضع النص وتغيير خصائص الخط والخلفية.

## المتطلبات المسبقة

- أضف ملفات الترويسة والمكتبات من حزمة تطوير Aspose.PDF for C++ إلى مشروع C++.
- اجعل خط Times New Roman متاحًا في البيئة التي يعمل فيها التطبيق.
- جهّز مسار ملف قابل للكتابة لإخراج ملف PDF.

لمزيد من تعليمات إعداد المشروع، راجع [تثبيت Aspose.PDF for C++](/pdf/ar/cpp/installation/).

## إنشاء PDF

تنفّذ الدالة `SimpleExample` الخطوات التالية:

1. أنشئ كائنًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة جديدة باستدعاء [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ كائنًا من الفئة [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) يحتوي على النص "Hello, world!".
1. حدّد موضع مقطع النص عند الإحداثيات (100, 600) باستخدام [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/).
1. اضبط حجم الخط إلى 12 وابحث عن Times New Roman باستخدام [FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) في [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/).
1. اضبط لون الخلفية على الأزرق ولون النص على الأصفر باستخدام [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/).
1. أنشئ كائنًا من الفئة [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) للصفحة وألحق النص بـ [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/).
1. احفظ المستند في `outputFile` مع [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

## مثال كود C++

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## تشغيل والتحقق

مرّر مسار إخراج قابل للكتابة إلى `SimpleExample(outputFile)`, شغِّل التطبيق، وافتح ملف PDF المُولَّد. تأكَّد من ظهور \"Hello, world!\" في الموقع المطلوب وأن ألوان النص والخلفية تتطابق مع القيم المُكوَّنة.

## الخطوات التالية

- [إنشاء ملف PDF بصورة ونص وجدول](/pdf/ar/cpp/complex-pdf-example/) عن طريق دمج أنواع محتوى متعددة في مستند واحد.
- [إنشاء مستندات PDF بلغة C++](/pdf/ar/cpp/working-with-documents/) لاستكشاف خيارات إضافية لإنشاء المستندات.
