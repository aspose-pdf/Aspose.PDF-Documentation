---
title: استخراج النص الأساسي في C++
linktitle: استخراج النص الأساسي
type: docs
weight: 10
url: /ar/cpp/basic-text-extraction/
description: استخراج النص من جميع الصفحات أو الصفحة الأولى أو الفقرات المكتشفة باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخراج نص وثيقة PDF والصفحة والفقرة في C++
Abstract: تعرّف على كيفية استخراج النص من جميع صفحات PDF أو صفحة محددة باستخدام TextAbsorber في Aspose.PDF for C++. استخدم ParagraphAbsorber لفحص الفقرات المكتشفة وجمع نصها.
---

استخراج النص من جميع الصفحات أو الصفحة الأولى أو الفقرات المكتشفة باستخدام Aspose.PDF for C++.

## استخراج النص من جميع الصفحات

جمع نص المستند في ملف إخراج واحد.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).
1. مرّر الـ absorber إلى طريقة Accept() لمجموعة الصفحات.
1. اقرأ الخاصية Text للـ absorber.
1. اكتب النص المستخرج إلى ملف الإخراج.

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```

