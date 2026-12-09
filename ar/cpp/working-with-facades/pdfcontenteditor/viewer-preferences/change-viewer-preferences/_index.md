---
title: تغيير تفضيلات عارض PDF في C++
linktitle: تغيير تفضيلات عارض PDF
type: docs
weight: 10
url: /ar/cpp/change-viewer-preferences/
description: تغيير تفضيلات عارض PDF في C++ باستخدام واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تغيير تفضيلات عارض PDF باستخدام واجهة PdfContentEditor
Abstract: قراءة العلامات الحالية لتفضيلات العارض وتعيين البت الإضافي الممثل بـ 1.
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تغيير تفضيلات العارض

قراءة العلامات الحالية لتفضيلات العارض وتعيين البت الإضافي الممثل بـ 1.

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اضبط أعلام العارض باستخدام [PdfContentEditor::ChangeViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/changeviewerpreference/).
1. اقرأ أعلام العارض باستخدام [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. احفظ ملف PDF الناتج باستخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ChangeViewerPreferences(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->ChangeViewerPreference(editor->GetViewerPreference() | 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
