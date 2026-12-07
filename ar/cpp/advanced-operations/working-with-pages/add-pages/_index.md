---
title: إضافة صفحات PDF في C++
linktitle: إضافة صفحات
type: docs
weight: 10
url: /ar/cpp/add-pages/
description: إضافة صفحات فارغة، وإدراج صفحة في موضع محدد، أو نسخ صفحة من PDF آخر باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: الإلحاق، الإدراج، ونسخ الصفحات إلى ملفات PDF في C++
Abstract: تعلم كيفية إلحاق صفحة PDF فارغة أو إدراج واحدة في موقع محدد باستخدام Aspose.PDF for C++. مثال منفصل ينسخ صفحة من مستند PDF آخر.
---

إضافة صفحات فارغة، وإدراج صفحة في موضع محدد، أو نسخ صفحة من PDF آخر باستخدام Aspose.PDF for C++.

## إضافة صفحة فارغة في النهاية

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) على المستند [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## إدراج صفحة فارغة

استخدم ملف PDF كإدخال يحتوي على صفحة واحدة على الأقل.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. استدعِ [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) تشغيل [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) في الموضع 2.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## نسخ صفحة من مستند آخر

يحتوي الإخراج على صفحة نصية جديدة تليها الصفحة المنسوخة.

1. أنشئ إخراج [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) وفتح ملف PDF الإدخال.
1. أضف صفحة أولى بـ [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).
1. استدعِ [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) لإلحاق الصفحة 1 من ملف PDF الإدخال.
1. احفظ النتيجة باستخدام [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
