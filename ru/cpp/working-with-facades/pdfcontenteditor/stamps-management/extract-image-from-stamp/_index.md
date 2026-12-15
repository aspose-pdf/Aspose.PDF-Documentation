---
title: "Извлечение изображения из штампа на C++"
linktitle: "Извлечение изображения из штампа"
type: docs
weight: 10
url: /ru/cpp/extract-image-from-stamp/
description: "Извлечение изображения из штампа в C++ с использованием фасада PdfContentEditor в Aspose.PDF."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлечение изображения из штампа с помощью фасада PdfContentEditor"
Abstract: "Считывание штампов страницы 1 и сохранение первого изображения штампа в формате PNG. Генерация ошибки, если штампы не найдены."
---

Для выполнения этой задачи используйте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). Примеры ниже сохраняют исходный код на C++ и шаги справочника API.

## Извлечение изображения из штампа

Считывание штампов страницы 1 и сохранение первого изображения штампа в формате PNG. Генерация ошибки, если штампы не найдены.

1. Создайте [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Считайте сведения о штампе со страницы с использованием [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/).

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
