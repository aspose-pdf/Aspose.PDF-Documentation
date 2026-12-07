---
title: نقل صفحات PDF في C++
linktitle: نقل الصفحات
type: docs
weight: 80
url: /ar/cpp/move-pages/
description: نقل الصفحات إلى ملف PDF جديد أو نقل صفحة إلى نهاية المستند الأصلي باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نقل صفحات PDF وإعادة ترتيب مستند في C++
Abstract: تعرّف على كيفية نقل صفحة واحدة أو عدة صفحات إلى ملف PDF جديد باستخدام Aspose.PDF for C++. مثال آخر ينقل الصفحة الثانية إلى نهاية المستند الأصلي.
---

نقل الصفحات إلى ملف PDF جديد أو نقل صفحة إلى نهاية المستند الأصلي باستخدام Aspose.PDF for C++.

## نقل صفحة إلى مستند جديد

قدّم مسارات مختلفة لـ sourceOutputFile و outputFile. يجب أن يحتوي الإدخال على الصفحة 2.

1. افتح ملف PDF الإدخال وأنشئ وجهة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) لنسخ الصفحة 2 إلى الوجهة.
1. استدعِ [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) لإزالة الصفحة 2 من المصدر.
1. احفظ المصدر والوجهة المعدلين إلى مسارات منفصلة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## نقل صفحات متعددة إلى مستند جديد

استخدم ملف PDF يحتوي على صفحتين على الأقل ومسارات إخراج متميزة.

1. افتح ملف PDF الإدخال وأنشئ وجهة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. انسخ الصفحات 1 و 2 إلى الوجهة باستخدام [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. احفظ الوجهة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. مرّر مصفوفة الصفحات المحددة إلى [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) على المصدر.
1. احفظ المصدر المعدل إلى sourceOutputFile باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## نقل الصفحة 2 إلى النهاية

هذا المثال ينقل الصفحة 2 إلى النهاية؛ لا يقبل موقع وجهة تعسفي.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. ألحق نسخة من الصفحة 2 باستخدام [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. أزل الصفحة الأصلية 2 باستخدام [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/).
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
