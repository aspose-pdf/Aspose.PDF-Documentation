---
title: استخراج صورة من طابع في C++
linktitle: استخراج صورة من طابع
type: docs
weight: 10
url: /ar/cpp/extract-image-from-stamp/
description: استخراج صورة من طابع في C++ باستخدام واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: استخراج صورة من طابع باستخدام واجهة PdfContentEditor
Abstract: قراءة طوابع الصفحة 1 وحفظ أول صورة طابع كـ PNG. إلقاء خطأ إذا لم يتم العثور على أي طوابع.
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## استخراج صورة من طابع

قراءة طوابع الصفحة 1 وحفظ أول صورة طابع كـ PNG. إلقاء خطأ إذا لم يتم العثور على أي طوابع.

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اقرأ معلومات ختم الصفحة باستخدام [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <stdexcept>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImageFromStamp(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    editor->BindPdf(inputFile);
    auto infos = editor->GetStamps(1);
    if (infos->get_Length() == 0)
        throw std::runtime_error("No stamps found");
    infos->idx_get(0)->get_Image()->Save(outputFile, System::Drawing::Imaging::ImageFormat::get_Png());
}
} // namespace Facades::Examples::PDF_ContentEditor
```
