---
title: إضافة وحذف إشارات PDF في C++
linktitle: إضافة وحذف إشارة مرجعية
type: docs
weight: 10
url: /ar/cpp/add-and-delete-bookmark/
description: إنشاء إشارات مرجعية وتدرجات مخطط هيكلية أب‑ابن وحذف إشارة واحدة أو جميع الإشارات باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: بناء وإزالة هياكل إشارات PDF في C++
Abstract: استخدم OutlineItemCollection و OutlineCollection لإضافة وإزالة إشارات PDF. الأمثلة تنشئ وجهة صفحة، تبني هيكلية أب‑ابن، وتحذف الإشارات حسب العنوان أو تزيل شجرة الفهرس الكاملة.
---

إشارات PDF هي مدخلات في شجرة الفهرس الخاصة بالمستند. هذه الأمثلة تضيف إشارة تستهدف الصفحة 1، تُنشئ هيكلية أب‑ابن، وتزيل مدخلات الفهرس.

قم بتهيئة مجموعة تطوير برامج Aspose.PDF for C++ وإنشاء دليل الإخراج قبل تشغيل الأمثلة التي تحفظ ملفًا. تحتفظ المقاطع البرمجية بملفات التضمين الأصلية، ومعاملات الدالة، والإحداثيات، وإعدادات الإجراء، مع حذف رأس مشغل المشروع.

## إضافة إشارة

أنشئ إشارة Test Outline بخط غامق ومائل تستهدف الصفحة 1.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) في شجرة مخطط المستند.
1. حدد عنوانه، وعلم الخط المائل، وعلم الخط الغامق.
1. عيّن [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) استهداف الصفحة 1.
1. أضف العنصر باستخدام [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## إضافة إشارة مرجعية فرعية

إنشاء مخطط رئيسي مع مخطط فرعي متداخل، كلاهما غامق ومائل. يبني هذا المثال التسلسل الهرمي دون تعيين وجهة أو إجراء لأي من العنصرين.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ أصل وفرعي [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) الكائنات.
1. عيّن عناوينهما وأنماط النص.
1. أضف العنصر الفرعي إلى العنصر الرئيسي باستخدام [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/).
1. أضف العنصر الرئيسي إلى المستند [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## حذف إشارة مرجعية حسب العنوان

احذف إدخال المخطط التفصيلي المسمى Child Outline باستخدام التحميل المستند إلى العنوان.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. احصل على المستند [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/).
1. استدعِ [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) مع Child Outline.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## حذف جميع العلامات المرجعية

إزالة إدخالات مخطط المستند باستخدام نسخة Delete() التي لا تتطلب أي وسيط.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) في مجموعة مخطط المستند.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
