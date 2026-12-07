---
title: قائمة الطوابع في C++
linktitle: قائمة الطوابع
type: docs
weight: 70
url: /ar/cpp/list-stamps/
description: قائمة الطوابع في C++ باستخدام واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: قائمة الطوابع باستخدام واجهة PdfContentEditor
Abstract: اطبع عدد الطوابع المسترجعة للصفحة 1.
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## قائمة الطوابع

اطبع عدد الطوابع المسترجعة للصفحة 1.

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. اقرأ معلومات ختم الصفحة باستخدام [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/).
1. اطبع النتائج أو رسائل التشخيص المعروضة في المثال.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <drawing/image.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ListStamps(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto stamps = editor->GetStamps(1);
    std::cout << "Stamps on page 1: " << stamps->get_Length() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
