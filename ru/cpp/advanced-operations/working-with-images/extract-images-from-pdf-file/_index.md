---
title: "Извлечение изображений из PDF на C++"
linktitle: "Извлечение изображений"
type: docs
weight: 30
url: /ru/cpp/extract-images-from-pdf-file/
description: "Сохраните встроенное изображение PDF, извлеките изображения, расположение которых находится в области, и прочитайте альтернативный текст изображения с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF изображений и чтение альтернативного текста на C++"
Abstract: "Изучите, как сохранить встроенное PDF изображение и фильтровать расположения изображений по региону страницы с помощью Aspose.PDF for C++. Отдельный пример читает альтернативный текст и выводит первый возвращаемый элемент для каждого обнаруженного расположения."
---

Сохраните встроенное изображение PDF, извлеките изображения, расположение которых находится в области, и прочитайте альтернативный текст изображения с помощью Aspose.PDF for C++.

## Сохранение первого изображения

Входные данные должны содержать хотя бы одно изображение на странице 1. Эта операция экспортирует встроенное изображение, а не отрендеренную страницу.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте поток вывода файла.
1. Выберите первый ресурс [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) на странице 1.
1. Вызовите [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) на изображении с потоком вывода.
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

## Извлечение изображений, размещенные внутри области

Например, image_index.jpg становится image_1.jpg, image_2.jpg и т.д. Функция фильтрует размещения по их прямоугольникам и экспортирует полные встроенные изображения; она не обрезает пиксели изображения до области.

1. Укажите имя выходного файла, содержащее литеральный текст индекса.
1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обработайте страницу 1 с помощью [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Создайте регион [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) от (0, 0) до (590, 590).
1. Проверьте, содержатся ли оба нижний-левый и верхний-правый угловые элементы в регионе.
1. Для каждого совпадающего [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) сохраните его [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) в выходной поток с номером.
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

## Чтение альтернативного текста изображения

Параметр outputFile не используется: данная функция записывает в консоль. Она выводит только первый возвращенный альтернативный текст для каждого размещения. Используйте версию SDK, которая предоставляет GetAlternativeText().

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обработайте страницу 1 с помощью [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Проходите по обнаруженным [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) объектам.
1. Вызовите [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) для каждого [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) с страницей.
1. Выведите первый возвращенный элемент или пустую строку, если ничего не возвращено.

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
