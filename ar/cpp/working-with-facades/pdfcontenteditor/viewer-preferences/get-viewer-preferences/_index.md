---
title: الحصول على تفضيلات عارض PDF في C++
linktitle: الحصول على تفضيلات عارض PDF
type: docs
weight: 20
url: /ar/cpp/get-viewer-preferences/
description: الحصول على تفضيلات عارض PDF في C++ باستخدام واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: الحصول على تفضيلات عارض PDF باستخدام واجهة PdfContentEditor
Abstract: طباعة علامات تفضيلات العارض الحالية.
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## الحصول على تفضيلات العارض

طباعة علامات تفضيلات العارض الحالية.

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اقرأ أعلام العارض باستخدام [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
