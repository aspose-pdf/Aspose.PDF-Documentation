---
title: "Обрезать PDF-страницы на C++"
linktitle: "Обрезка страниц"
type: docs
weight: 40
url: /ru/cpp/crop-pages/
description: "Изменить PDF рамки страниц или обрезать первую страницу до первого обнаруженного расположения изображения с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установить PDF рамки страниц и обрезку до границ изображения на C++"
Abstract: "Изучите, как изменить PDF рамки страниц на заданный прямоугольник с помощью Aspose.PDF for C++. Еще один пример обрезает первую страницу до границ первого обнаруженного расположения изображения."
---

Изменить PDF рамки страниц или обрезать первую страницу до первого обнаруженного расположения изображения с помощью Aspose.PDF for C++.

## Установка рамок страниц на прямоугольник

В примере MediaBox остается без изменений. Изменения рамок страниц влияют на видимые или производственные области и не удаляют содержимое за пределами рамок.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) с помощью заданных координат.
1. УстановкаCropBox, TrimBox, ArtBox и BleedBox для первой страницы [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## Обрезка до первого размещения изображения

Эта команда обрезает только до первого размещения изображения; она не вычисляет ограничивающую рамку для всего текста, изображений или другого содержимого.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) и обработать страницу 1.
1. Если имеется размещение изображения, назначить его прямоугольник первой области обрезки CropBox [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. В противном случае вывести сообщение о том, что изображения не найдены.
1. Сохраните результат с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
