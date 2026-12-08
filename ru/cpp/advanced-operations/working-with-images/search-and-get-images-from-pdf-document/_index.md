---
title: "Просмотр изображений в PDF в C++"
linktitle: "Поиск и получение изображений"
type: docs
weight: 50
url: /ru/cpp/search-and-get-images-from-pdf-document/
description: "Проверить размеры размещения изображения, координаты, разрешение, типы цветов и трансформации рисования на первой странице PDF с Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитать геометрию изображения PDF, разрешение и типы цветов в C\\u002B\\u002B"
Abstract: "Узнайте, как проверять координаты размещения изображения, его размеры, разрешение и типы цветов с помощью Aspose.PDF for C++. Примеры также отслеживают матрицы рисования для вычисления размеров отображаемого изображения и эффективного разрешения на первой странице."
---

Проверить размеры размещения изображения, координаты, разрешение, типы цветов и трансформации рисования на первой странице PDF с Aspose.PDF for C++.

## Чтение параметров размещения изображения

Размеры размещения и координаты указаны в точках PDF, а не в пикселях исходного изображения. Параметр outputFile не используется; результаты выводятся в консоль.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Перебирайте каждый [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Прочитайте ширину, высоту и координаты нижнего левого угла размещения [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Прочитайте горизонтальное и вертикальное разрешения и выведите результаты.

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## Подсчитайте типы цветов размещения изображения

Это подсчитывает обнаруженные размещения, поэтому один ресурс изображения может учитываться несколько раз. Результаты BlackAndWhite и Undefined включены в общий подсчёт, но не учитываются в счетчиках отдельных категорий. Параметр outputFile не используется.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Прочитайте [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) из каждого размещения [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Подсчитайте значения [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/): Grayscale и Rgb.
1. Выведите общее количество размещений и количество в двух категориях.

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## Проверка матриц отрисовки и эффективное разрешение

Этот пример проверяет прямые вызовы изображений в потоке содержимого первой страницы. Он не рекурсивно проходит по Form XObjects и не сообщает о встроенных изображениях. Параметр outputFile не используется.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и получите её [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Инициализируйте стек с идентичным [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Отслеживать [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) и [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) операторы и применять [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) трансформации.
1. Для каждого оператора [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), задающего имя ресурса изображения, вычислить отображаемую ширину и высоту из матрицы.
1. Пропустить результаты нулевого размера и вычислить разрешение как размер пикселя, умноженный на 72, и делённый на отображаемый размер.
1. Выведите имя ресурса, отображаемый размер и эффективное разрешение.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
