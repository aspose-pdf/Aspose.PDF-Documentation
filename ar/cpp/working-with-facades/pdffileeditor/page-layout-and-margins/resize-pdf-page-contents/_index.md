---
title: تغيير حجم محتويات صفحات PDF في C++
linktitle: تغيير حجم محتويات صفحات PDF
type: docs
weight: 30
url: /ar/cpp/resize-pdf-page-contents/
description: تغيير حجم محتويات صفحات PDF في C++ باستخدام واجهة PdfFileEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: تغيير حجم محتويات صفحات PDF باستخدام واجهة PdfFileEditor
Abstract: تغيير حجم المحتوى في الصفحات 1 و 3 باستخدام الأبعاد 400 و 750. إلقاء خطأ إذا أعاد ResizeContents القيمة false. تغيير حجم المحتوى في الصفحات 1 و 2 باستخدام هوامش نسبية بنسبة 10 على كل جانب.
---

استخدام [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## تغيير حجم محتويات صفحة PDF

قُم بإعادة تحجيم المحتوى على الصفحات 1 و 3 باستخدام الأبعاد 400 و 750. ارمِ خطأ إذا أعادت ResizeContents القيمة false.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. أعد تحجيم محتوى الصفحة باستخدام [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## تغيير حجم المحتوى بهوامش نسبية

تغيير حجم المحتوى في الصفحات 1 و 2 باستخدام هوامش نسبية قدرها 10٪ على كل جانب.

1. أنشئ [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. أعد تحجيم محتوى الصفحة باستخدام [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
