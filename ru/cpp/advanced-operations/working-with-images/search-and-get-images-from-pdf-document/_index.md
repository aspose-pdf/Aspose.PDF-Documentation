---
title: "Проверка свойств изображений в PDF на C++"
linktitle: "Свойства изображений"
type: docs
weight: 50
url: /ru/cpp/search-and-get-images-from-pdf-document/
description: "Просмотрите размеры, координаты, разрешение, типы цветов и преобразования рисования размещения изображений на первой PDF-странице с помощью Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Прочитайте PDF Геометрия изображения, разрешение и типы цветов на C++"
Abstract: "Изучите, как просматривать координаты, размеры, разрешение и типы цветов размещения изображений с помощью Aspose.PDF for C++. Примеры также отслеживают матрицы рисования для расчета отображаемых размеров изображений и эффективного разрешения на первой странице."
---

Просмотрите размеры, координаты, разрешение, типы цветов и преобразования рисования размещения изображений на первой PDF-странице с помощью Aspose.PDF for C++.

## Чтение параметров размещения изображения

Размеры и координаты размещения указаны в PDF точках, а не в пикселях исходного изображения. Параметр outputFile не используется; результаты записываются в консоль.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обработайте страницу 1 с помощью [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Проходите по каждому [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/).
1. Считайте ширину, высоту и координаты нижнего левого угла размещения [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Считайте горизонтальное и вертикальное разрешение и выведите результаты.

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

## Подсчёт размещённых изображений по типу цвета

Это подсчитывает обнаруженные размещения, поэтому одно ресурсное изображение может быть подсчитано более одного раза. Результаты BlackAndWhite и Undefined включаются в общее количество, но не в счетчики ни одной категории. Параметр outputFile не используется.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Обработайте страницу 1 с помощью [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/).
1. Считайте [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) из каждого размещения [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/).
1. Подсчитайте значения [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) Grayscale и Rgb.
1. Выведите общее количество размещений и количество элементов в двух категориях.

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

## Проверка матриц рисования и эффективное разрешение

В этом примере проверяются прямые вызовы изображений в первом потоке содержимого страницы. Он не рекурсивно обходит объекты форм XObject и не отчитывается о встроенных изображениях. Параметр outputFile не используется.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите страницу 1 и получите ее [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/).
1. Инициализируйте стек с единичной матрицей [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/).
1. Отслеживайте операторы [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) и [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) и применяйте преобразования [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/).
1. Для каждого оператора [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), указывающего ресурс изображения, вычислите отображаемую ширину и высоту из матрицы.
1. Пропускайте результаты нулевого размера и вычисляйте разрешение как размер пикселей, умноженный на 72 и разделенный на отображаемый размер.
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
