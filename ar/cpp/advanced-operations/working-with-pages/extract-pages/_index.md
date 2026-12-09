---
title: استخراج صفحات PDF في C++
linktitle: استخراج الصفحات
type: docs
weight: 60
url: /ar/cpp/extract-pages/
description: نسخ صفحات PDF المحددة إلى مستند جديد مع الاحتفاظ بملف الإدخال باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نسخ صفحات PDF المحددة إلى مستندات منفصلة في C++
Abstract: تعرف على كيفية استخراج صفحة واحدة أو عدة صفحات PDF إلى مستند جديد باستخدام Aspose.PDF for C++. تقوم الأمثلة بنسخ الصفحات المحددة مع الاحتفاظ بملف الإدخال.
---

نسخ صفحات PDF المحددة إلى مستند جديد مع الاحتفاظ بملف الإدخال باستخدام Aspose.PDF for C++.

## استخراج صفحة واحدة

يجب أن يحتوي ملف PDF المدخل على الصفحة 2. لا يتم تعديل المستند المصدر.

1. افتح ملف PDF المدخل وأنشئ مخرجا [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) لنسخ الصفحة 2 إلى المستند الناتج.
1. احفظ المخرج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## استخراج عدة صفحات

يجب أن يحتوي ملف PDF الإدخال على ثلاث صفحات على الأقل.

1. افتح ملف PDF المدخل وأنشئ مخرجا [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ مصفوفة تحتوي على أرقام الصفحات 2 و 3.
1. استدعِ [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) لكل صفحة مختارة بالترتيب المقدم.
1. احفظ المخرج باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
