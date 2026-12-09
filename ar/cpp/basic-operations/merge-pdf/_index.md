---
title: دمج ملفات PDF في C++
linktitle: دمج ملفات PDF
type: docs
weight: 50
url: /ar/cpp/merge-pdf/
description: دمج ملفين PDF في مستند واحد في C++ عن طريق إلحاق الصفحات باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: دمج مستندين PDF عن طريق إلحاق الصفحات في C++
Abstract: تعلم كيفية دمج ملفين PDF باستخدام Aspose.PDF for C++. افتح كلا المستندين، ألحق صفحات المستند الثاني إلى الأول، واحفظ ملف PDF المدمج.
---

دمج ملفات PDF ذات الصلة في مستند واحد عن طريق إلحاق مجموعات صفحاتها.

## دمج مستندين PDF

1. افتح كلا ملفي الإدخال كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) الكائنات.
1. ألحق صفحات المستند الثاني بالأول باستخدام [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;


void MergeDocuments(String inputDir, String outputFile) {
	auto inputFile1 = System::IO::Path::Combine(inputDir, u"sample1.pdf");
	auto inputFile2 = System::IO::Path::Combine(inputDir, u"sample2.pdf");
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```
