---
title: "Извлечение изображения из PDF в формате JPEG на C++"
linktitle: "Сохранение изображения в JPEG"
type: docs
weight: 20
url: /ru/cpp/extract-images-from-the-pdf-file/
description: "Сохранение вложенного ресурса изображения из страницы PDF в формате JPEG с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Сохранение встроенного изображения PDF в формате JPEG на C++"
Abstract: "Изучите, как получить доступ к первому ресурсу изображения на первой странице PDF с помощью Aspose.PDF for C++. Пример сохраняет этот XImage в выходной поток с использованием кодирования JPEG."
---

Сохранение вложенного ресурса изображения из страницы PDF в формате JPEG с использованием Aspose.PDF for C++.

## Извлечение первого изображения со страницы 1

Экспорт одного изображения из коллекции ресурсов первой страницы.

Входные данные должны содержать страницу 1 и хотя бы один ресурс изображения. В примере не выполняется перебор всех изображений.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и извлеките её первый ресурс [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Откройте записываемый выходной поток.
1. Сохраните изображение, используя кодирование JPEG.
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
