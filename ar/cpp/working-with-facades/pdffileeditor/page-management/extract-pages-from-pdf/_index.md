---
title: استخراج الصفحات من PDF بلغة C++
linktitle: استخراج الصفحات من PDF
type: docs
weight: 30
url: /ar/cpp/extract-pages-from-pdf/
description: استخراج الصفحات من PDF في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخراج الصفحات من PDF باستخدام واجهة PdfFileEditor
Abstract: استخراج الصفحات بالترتيب 1, 4, 3.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## استخراج الصفحات من PDF

استخراج الصفحات بالترتيب 1, 4, 3.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. استخرج الصفحات المحددة باستخدام [PdfFileEditor::Extract()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/extract/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractPagesFromPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Extract(inputFile, MakeArray<int32_t>({1, 4, 3}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
