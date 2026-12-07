---
title: قسّم PDF إلى النهاية في C++
linktitle: قسّم PDF إلى النهاية
type: docs
weight: 40
url: /ar/cpp/split-pdf-to-end/
description: قسّم PDF إلى النهاية في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قسّم PDF إلى النهاية باستخدام واجهة PdfFileEditor
Abstract: اكتب الصفحات من الصفحة 2 حتى النهاية في PDF جديد.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## قسّم PDF إلى النهاية

اكتب الصفحات من الصفحة 2 حتى النهاية في PDF جديد.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. اكتب نطاق الصفحات النهائي باستخدام [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
