---
title: إزالة ترقيم Bates PDF في C++
linktitle: إزالة ترقيم Bates
type: docs
weight: 100
url: /ar/cpp/remove-bates-numbering/
description: إزالة ترقيم Bates من مجموعة صفحات المستند باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إزالة معرفات Bates من صفحات PDF في C++
Abstract: مرّر جميع صفحات المستند إلى PageCollectionExtensions::DeleteBatesNumbering واحفظ النتيجة. العملية تستهدف ترقيم Bates بدلاً من نص رقم الصفحة العشوائي.
---

مرّر مجموعة صفحات المستند بالكامل إلى DeleteBatesNumbering(). على عكس أمثلة القطع الأولى للصفحة، تقوم هذه الدالة بمعالجة ترقيم Bates عبر المستند.

قم بتكوين SDK واختر مسار إخراج قابل للكتابة.

## حذف ترقيم Bates

إزالة ترقيم Bates من خلال طريقة امتداد مجموعة الصفحات.

1. افتح ملف PDF الإدخال باستخدام [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. مرّر صفحات المستند إلى [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## موضوعات ذات صلة بعناصر PDF

- [إضافة ترقيم Bates](/pdf/ar/cpp/add-bates-numbering/)
- [العمل مع عناصر PDF](/pdf/ar/cpp/artifacts/)
