---
title: استخراج النص بناءً على المنطقة في C++
linktitle: استخراج بناءً على المنطقة
type: docs
weight: 20
url: /ar/cpp/region-based-extraction/
description: استخراج النص من مستطيل صفحة وفحص مثال هندسة الفقرة المقدم باستخدام Aspose.PDF for C++.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخراج نص PDF داخل مستطيل صفحة في C++
Abstract: تعرّف على كيفية تقييد استخراج نص PDF إلى مستطيل في صفحة مختارة باستخدام Aspose.PDF for C++. قم بتكوين TextSearchOptions و LimitToPageBounds، ثم استخدم TextAbsorber لكتابة نص المنطقة إلى ملف.
---

## استخراج النص من مستطيل

قصر استخراج النص على منطقة مُحدَّدة في صفحة مختارة.

قدّم رقم صفحة صالح ومستطيل في نظام إحداثيات الصفحة.

1. افتح ملف PDF المدخل كـ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. أنشئ [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) و [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) باستخدام المُزوَّد [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. فعّل LimitToPageBounds وعيّن خيارات البحث.
1. حدد pageNumber واستدعِ Accept() مع الـ absorber.
1. اكتب النص المستخرج إلى ملف الإخراج.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```

