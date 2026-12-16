---
title: "Замена изображений в PDF на C++"
linktitle: "Замена изображений"
type: docs
weight: 40
url: /ru/cpp/replace-image-in-existing-pdf-file/
description: "Замените ресурс изображения или первое обнаруженное размещение изображения на первой PDF-странице с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Обновите PDF Ресурсы и размещения изображений на C++"
Abstract: "Узнайте, как заменить первый ресурс изображения или первое обнаруженное размещение изображения на PDF-странице с помощью Aspose.PDF for C++. Оба примера загружают заменяемый JPEG из каталога входных PDF и сохраняют обновленный документ."
---

Замените ресурс изображения или первое обнаруженное размещение изображения на первой PDF-странице с помощью Aspose.PDF for C++.

## Замена ресурса изображения

Входные данные должны содержать ресурс изображения на позиции 1 на странице 1. Замена ресурса может повлиять на каждое размещение, использующее этот ресурс.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Откройте sample_new.jpg из каталога PDF.
1. Выберите первую страницу [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) и вызовите [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Закройте поток замены изображения.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## Замена первого обнаруженного размещения изображения

Если не найдено размещение, файл PDF сохраняется без замены. Пример открывает файл замены перед проверкой размещений.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Откройте sample_new.jpg из каталога PDF.
1. Обработайте страницу 1 с помощью [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Если существует размещение, вызовите [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) на первом [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) с потоком.
1. Сохраните PDF с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Закройте поток замены изображения.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
