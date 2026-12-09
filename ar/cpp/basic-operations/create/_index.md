---
title: إنشاء مستند PDF برمجيًا
linktitle: إنشاء PDF
type: docs
weight: 10
url: /ar/cpp/create-document/
description: إنشاء مستند PDF بلغة C++, إضافة صفحة ونص، وحفظه باستخدام Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إنشاء صفحة PDF بنص في C++
Abstract: تعلم كيفية إنشاء مستند PDF، إضافة صفحة، وإدراج TextFragment باستخدام Aspose.PDF for C++. المثال يحفظ مستندًا بصفحة واحدة يحتوي على نص Hello World!
---

إنشاء ملفات PDF برمجيًا للتقارير والفواتير وغيرها من المستندات التي يتم توليدها.

## إنشاء PDF بنص

1. أنشئ كائنًا فارغًا من الفئة [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أضف صفحة إلى المستند مع [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. أنشئ [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) تحتوي على Hello World!.
1. أضف مقطع النص إلى مجموعة [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) للصفحة.
1. احفظ النتيجة باستخدام [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreatePDF(String path_outfile) {
    // Initialize document object
    auto document = MakeObject<Document>();
    // Add page
    auto page = document->get_Pages()->Add();

    // Add text to new page
    auto textFragment = MakeObject<TextFragment>(u"Hello World!");
    page->get_Paragraphs()->Add(textFragment);

    // Save updated PDF
    document->Save(path_outfile);
}
```
