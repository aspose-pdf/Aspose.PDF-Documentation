---
title: "Извлечение векторной графики из PDF на C++"
linktitle: "Извлечение векторных данных из PDF"
type: docs
weight: 80
url: /ru/cpp/extract-vector-data-from-pdf/
description: "Просмотрите свойства векторной графики и экспортируйте графику страницы или элемента в SVG с Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Просмотрите PDF Векторные элементы и экспортируйте SVG на C++"
Abstract: "Изучите, как просматривать границы, позиции и количество операторов графических элементов с помощью GraphicsAbsorber в Aspose.PDF for C++. Примеры экспортируют графику страницы или выбранных элементов в SVG и демонстрируют объединение сериализованного содержимого элементов."
---

Просмотрите свойства векторной графики и экспортируйте графику страницы или элемента в SVG с Aspose.PDF for C++.

## Просмотр графических элементов

Запишите границы, позиции и количество операторов для обнаруженных графических элементов на странице 1.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/) и перейдите на страницу 1.
1. Пройдитесь по его [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) коллекции.
1. Прочитайте Rectangle, Position и количество операторов.
1. Запишите отчет в выходной файл.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractGraphicsElements(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto text = MakeObject<System::Text::StringBuilder>();
    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        text->Append(u"Element ")->Append(index)
            ->Append(u": Rectangle = ")
            ->Append(element->get_Rectangle())
            ->Append(u", Position = ")
            ->Append(element->get_Position())
            ->Append(u", Operators = ")
            ->Append(element->get_Operators()->get_Count())
            ->Append(u"\n");
        index++;
    }
    System::IO::File::WriteAllText(outputFile, text->ToString());
}
```

## Сохранение векторной графики страницы как SVG

Попытайтесь экспортировать векторную графику с страницы 1.

Пример не проверяет возвращаемое значение метода. Проверьте, успешно ли произошел экспорт, прежде чем использовать результат.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите первый [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).
1. Вызовите [TrySaveVectorGraphics()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) с путем вывода.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;

void SaveVectorGraphicsToSvg(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    page->TrySaveVectorGraphics(outputFile);
}
```

## Сохранение графических элементов как отдельные файлы SVG

Экспортируйте каждый поглощенный графический элемент в файл в подкаталоге subpaths.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Создайте выходной подкаталог subpaths.
1. Пройдитесь по коллекции [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Вызовите [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) с уникальным именем файла subpath_N.svg.

```cpp
#include <system/io/directory.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSubpathsToSvgs(System::String inputFile, System::String outputDir)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));
    auto subpathsDir = System::IO::Path::Combine(outputDir, u"subpaths");
    System::IO::Directory::CreateDirectory_(subpathsDir);

    int index = 1;
    for (auto& element : absorber->get_Elements()) {
        element->SaveToSvg(System::IO::Path::Combine(subpathsDir, u"subpath_" + System::ObjectExt::ToString(index) + u".svg"));
        index++;
    }
}
```

## Объедините графические элементы в один SVG

Создайте документ SVG из сериализованного содержимого поглощенных элементов.

Помощник проверяет отсутствующие SVG-теги, но является строковым извлечением помощником. Он не объединяет обертывающие атрибуты или разрешает конфликты имен пространств и ID.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Создайте корневой элемент SVG в StringBuilder.
1. Сериализуйте каждый [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) с [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).
1. Используйте extractSvgContent(), чтобы удалить его внешнюю обертку SVG.
1. Добавьте внутреннее содержимое, закройте корневой элемент SVG и запишите выходной файл.

```cpp
#include <system/io/file.h>
#include <system/text/string_builder.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

String extractSvgContent(String svgData);

void ExtractListOfElementsToSingleImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<GraphicsAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    auto svg = MakeObject<System::Text::StringBuilder>();

    svg->Append(u"<svg xmlns=\"http://www.w3.org/2000/svg\">\n");
    for (auto& element : absorber->get_Elements()) {
        auto svgData = element->SaveToSvg();
        auto svgContent = extractSvgContent(svgData);
        svg->Append(svgContent)->Append(u"\n");
    }
    svg->Append(u"</svg>\n");
    System::IO::File::WriteAllText(outputFile, svg->ToString());
}

String extractSvgContent(String svgData) {
    if (svgData == String::Empty) {
        throw std::invalid_argument("SVG content must not be empty");
    }

    auto openingTagStart = svgData->IndexOf(u"<svg");
    if (openingTagStart < 0) {
        throw std::invalid_argument("SVG opening tag was not found");
    }

    auto openingTagEnd = svgData->IndexOf('>', openingTagStart);
    if (openingTagEnd < 0) {
        throw std::invalid_argument("SVG opening tag is not closed");
    }

    if (svgData->Substring(openingTagStart, openingTagEnd - openingTagStart).TrimEnd()->EndsWith(u"/")) {
        return String::Empty;
    }

    auto closingTagStart = svgData->LastIndexOf(u"</svg>");
    if (closingTagStart < openingTagEnd) {
        throw std::invalid_argument("SVG closing tag was not found");
    }

    return svgData->Substring(openingTagEnd + 1, closingTagStart - openingTagEnd - 1);
}
```

## Сохранение выбранного векторного элемента

Экспорт элемента, выбранного по индексу коллекции, при необходимости из размещения XForm.

Функция может не производить вывода, если запрашиваемые элементы отсутствуют. Эти индексы коллекции независимы от одноразрядных индексов страниц.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Перейдите к странице 1 с [GraphicsAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicsabsorber/).
1. Проверьте, содержит ли коллекция графики более одного элемента.
1. Выберите элемент по индексу 1.
1. Если это [XFormPlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/xformplacement/), экспортируйте его вложенный элемент по индексу 2, если он присутствует.
1. В противном случае экспортируйте выбранный [GraphicElement](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/) с [SaveToSvg()](https://reference.aspose.com/pdf/cpp/aspose.pdf.vector/graphicelement/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Vector/GraphicsAbsorber.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElementCollection.h>
#include <Aspose.PDF.Cpp/Vector/Model/GraphicElement.h>
#include <Aspose.PDF.Cpp/Vector/Model/XFormPlacement.h>

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Vector;
using namespace System;

void ExtractSingleVectorElement(System::String inputFile, System::String outputFile) {
    auto document = MakeObject<Document>(inputFile);
    auto graphicsAbsorber = MakeObject<GraphicsAbsorber>();
    auto page = document->get_Pages()->idx_get(1);

    graphicsAbsorber->Visit(page);
    if (graphicsAbsorber->get_Elements()->get_Count() > 1) {
        auto xformPlacement = graphicsAbsorber->get_Elements()->idx_get(1);
        if (xformPlacement->Is(XFormPlacement::Type())) {
            auto placement = System::ExplicitCast<XFormPlacement>(xformPlacement);
            if (placement->get_Elements()->get_Count() > 2) {
                placement->get_Elements()->idx_get(2)->SaveToSvg(outputFile);
            }
        }
        else {
            xformPlacement->SaveToSvg(outputFile);
        }
    }
}
```
