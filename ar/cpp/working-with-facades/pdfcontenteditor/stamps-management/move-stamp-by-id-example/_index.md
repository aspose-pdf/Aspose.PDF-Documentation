---
title: نقل الختم حسب المعرف في C++
linktitle: نقل الختم حسب المعرف
type: docs
weight: 80
url: /ar/cpp/move-stamp-by-id-example/
description: نقل الختم حسب المعرف في C++ مع واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: نقل الختم حسب المعرف مع واجهة PdfContentEditor
Abstract: نقل الختم بالمعرف 1 على الصفحة 1 إلى (200, 200).
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## نقل الختم حسب المعرف

نقل الختم بالمعرف 1 على الصفحة 1 إلى (200, 200).

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. تحريك الختم بالمعرف باستخدام [PdfContentEditor::MoveStampById()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/movestampbyid/).
1. احفظ ملف PDF الناتج باستخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MoveStampById(String inputFile, String outputFile)
{
    auto pdfContentEditor = MakeObject<PdfContentEditor>();

    pdfContentEditor->BindPdf(inputFile);

    int pageId = 1;
    int stampId = 1;
    double x = 200;
    double y = 200;

    pdfContentEditor->MoveStampById(pageId, stampId, x, y);

    pdfContentEditor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
