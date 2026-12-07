---
title: حذف صفحات PDF في C++
linktitle: حذف الصفحات
type: docs
weight: 50
url: /ar/cpp/delete-pages/
description: إزالة صفحة واحدة أو مجموعة مختارة من الصفحات من مستند PDF باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إزالة صفحة واحدة أو صفحات متعددة من ملفات PDF في C++
Abstract: تعلم كيفية حذف صفحة PDF واحدة أو مجموعة مختارة من الصفحات باستخدام Aspose.PDF for C++. احفظ المستند المُعدّل بعد إزالة الصفحات المحددة.
---

إزالة صفحة واحدة أو مجموعة مختارة من الصفحات من مستند PDF باستخدام Aspose.PDF for C++.

## حذف صفحة واحدة

يجب أن يحتوي ملف PDF الإدخال على الصفحة 2.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) تشغيل [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) للصفحة 2.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## حذف صفحات متعددة

يجب أن يحتوي ملف PDF الإدخال على الأقل على أربع صفحات.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ مصفوفة تحتوي على أرقام الصفحات 2 و 3 و 4.
1. تمرير المصفوفة إلى [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) تشغيل [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
