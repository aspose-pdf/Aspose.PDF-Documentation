---
title: تقسيم PDF إلى صفحات منفردة في C++
linktitle: تقسيم PDF إلى صفحات منفردة
type: docs
weight: 30
url: /ar/cpp/split-pdf-into-single-pages/
description: تقسيم PDF إلى صفحات منفردة في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تقسيم PDF إلى صفحات منفردة باستخدام واجهة PdfFileEditor
Abstract: تقسيم ملف PDF إلى صفحات فردية باستخدام outputFilePattern.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تقسيم PDF إلى صفحات منفردة

تقسيم ملف PDF إلى صفحات فردية باستخدام outputFilePattern.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. اكتب ملفات صفحات منفردة باستخدام [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
