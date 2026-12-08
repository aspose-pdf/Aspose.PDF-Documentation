---
title: "Извлечение изображений из PDF в C++"
linktitle: "Извлечение изображений"
type: docs
weight: 30
url: /ru/cpp/extract-images-from-pdf-file/
description: "Сохранить встроенное изображение PDF, извлечь изображения, размещённые в регионе, и прочитать альтернативный текст изображения, используя Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспортировать изображения PDF и прочитать альтернативный текст в C++"
Abstract: "Узнайте, как сохранить встроенное изображение PDF и фильтровать размещения изображений по региону страницы с помощью Aspose.PDF for C++. Отдельный пример читает альтернативный текст и выводит первый возвращённый элемент для каждого обнаруженного размещения."
---

Сохранить встроенное изображение PDF, извлечь изображения, размещённые в регионе, и прочитать альтернативный текст изображения, используя Aspose.PDF for C++.

## Сохранение первого изображения

Входные данные должны содержать как минимум один ресурс изображения на странице 1. Это экспортирует встроенное изображение, а не отрисованную страницу.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте поток выходного файла.
1. Выберите первый ресурс [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) на странице 1.
1. Вызовите [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) для изображения с выходным потоком.
1. Закройте поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## Извлечение изображений, размещённые внутри региона

Например, image_index.jpg становится image_1.jpg, image_2.jpg и так далее. Функция фильтрует размещения по их прямоугольникам и экспортирует полные встроенные изображения; она не обрезает пиксели изображения до региона.

1. Требуется имя выходного файла, содержащее буквальный текст индекса.
1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Создайте регион [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) от (0, 0) до (590, 590).
1. Проверьте, находятся ли обе угловые точки размещения — нижний левый и верхний правый — внутри региона.
1. Для каждого соответствующего [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) сохраните его [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) в нумерованный выходной поток.
1. Закройте каждый выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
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

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## Чтение альтернативного текста изображения  ZXerAB0024XZ Параметр outputFile не используется: эта функция пишет в консоль. Она выводит только первый возвращённый элемент alternative-text для каждого размещения. Используйте версию SDK, которая предоставляет GetAlternativeText()

Параметр outputFile не используется: данная функция записывает в консоль. Она выводит только первый возвращаемый элемент альтернативного текста для каждого размещения. Используйте версию SDK, которая предоставляет GetAlternativeText().

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Переберите обнаруженные объекты [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Вызовите [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) на каждом [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) с страницей.
1. Выведите первый возвращённый элемент, или пустую строку, если ничего не возвращено.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
