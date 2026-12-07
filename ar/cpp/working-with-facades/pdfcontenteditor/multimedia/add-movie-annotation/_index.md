---
title: إضافة تعليق فيلم في C++
linktitle: إضافة تعليق فيلم
type: docs
weight: 10
url: /ar/cpp/add-movie-annotation/
description: إضافة تعليق فيلم في C++ باستخدام واجهة PdfContentEditor في Aspose.PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: إضافة تعليق فيلم باستخدام واجهة PdfContentEditor
Abstract: إنشاء تعليق فيلم في الصفحة 1 باستخدام movieFile والمستطيل المعروض المقدم.
---

استخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) لهذه المهمة. الأمثلة أدناه تحتفظ بشفرة C++ الأصلية وخطوات مرجع API

## إضافة تعليق فيلم

إنشاء تعليق فيلم في الصفحة 1 باستخدام movieFile والمستطيل المعروض المقدم.

1. أنشئ [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. اربط إدخال PDF بـ [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. أنشئ توضيح الفيلم باستخدام [PdfContentEditor::CreateMovie()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createmovie/).
1. احفظ ملف PDF الناتج باستخدام [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddMovieAnnotation(String inputFile, String movieFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateMovie(Rectangle(80, 500, 220, 120), movieFile, 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
