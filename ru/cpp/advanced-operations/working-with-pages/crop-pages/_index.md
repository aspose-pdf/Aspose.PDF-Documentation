---
title: "Обрезать PDF-страницы в C++"
linktitle: "Обрезка страниц"
type: docs
weight: 40
url: /ru/cpp/crop-pages/
description: "Изменить PDF-страницы или обрезать первую страницу до первого обнаруженного расположения изображения с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Установите PDF границы страниц и обрезку до границ изображения в C++"
Abstract: "Изучите, как изменить PDF поля страницы на заданный прямоугольник с Aspose.PDF for C++. Другой пример обрезает первую страницу до границ первого обнаруженного размещения изображения."
---

Изменить PDF-страницы или обрезать первую страницу до первого обнаруженного расположения изображения с помощью Aspose.PDF for C++.

## Установка полей страницы на прямоугольник

В примере MediaBox остается без изменений. Изменения полей страницы влияют на видимые или производственные области и не удаляют содержимое за пределами этих полей.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) с использованием заданных координат.
1. Установите CropBox, TrimBox, ArtBox и BleedBox на первую [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Обрезать до первого размещения изображения

Это обрезает только до первого размещения изображения; оно не рассчитывает bounding box для всего текста, изображений или другого содержимого.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) и обработайте страницу 1.
1. Если существует размещение изображения, назначьте его прямоугольник на первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox.
1. В противном случае выведите сообщение, что изображения не найдены.
1. Сохраните результат с [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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
