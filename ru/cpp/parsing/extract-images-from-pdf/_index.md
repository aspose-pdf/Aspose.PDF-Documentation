---
title: "Извлечение изображений из PDF в C++"
linktitle: "Извлечение изображений из PDF"
type: docs
weight: 20
url: /ru/cpp/extract-images-from-the-pdf-file/
description: "Сохраните встроенный ресурс изображения с PDF-страницы в формате JPEG с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохраните встроенное изображение PDF в формате JPEG на C++"
Abstract: "Изучите, как получить первый ресурс изображения на первой PDF-странице с помощью Aspose.PDF for C++. Пример сохраняет это XImage в выходной поток с кодировкой JPEG."
---

Сохраните встроенный ресурс изображения с PDF-страницы в формате JPEG с помощью Aspose.PDF for C++.

## Извлечение первого изображения с страницы 1

Экспорт одного изображения из коллекции ресурсов первой страницы.

Входные данные должны содержать страницу 1 и хотя бы один ресурс изображения на ней. Пример не итерирует по всем изображениям.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и извлеките ее первый ресурс [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Откройте поток вывода для записи.
1. Сохраните изображение с использованием кодирования JPEG.
1. Закройте поток.

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
