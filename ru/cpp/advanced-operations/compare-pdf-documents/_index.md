---
title: "Сравнение документов PDF в C++"
linktitle: "Сравнение PDF"
type: docs
weight: 130
url: /ru/cpp/compare-pdf-documents/
description: "Сравните страницы PDF и целые документы в C++ с побочным выводом PDF, графическими отчетами и PNG‑изображениями различий."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Найдите различия страниц и документов PDF в C++"
Abstract: "Узнайте, как сравнивать выбранные страницы или целые документы PDF с Aspose.PDF for C++. Используйте сравнение рядом, графические отчеты PDF и PNG‑изображения для просмотра различий."
---

Aspose.PDF for C++ предоставляет API для сравнения выбранных страниц PDF или целых документов. Используйте [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) для отмеченных пар страниц и [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) для различий на основе изображений и графических отчетов PDF.

Следующие примеры принимают пути к входным и выходным файлам. Настройте ваш проект для включения и связывания Aspose.PDF for C++ и создайте каталоги вывода перед запуском функций.

## Сравнение страниц и экспортировать изображения различий

Экспортировать графические различия между первой страницей каждого входного PDF в виде PNG‑изображения. Пример также сохраняет восстановленное изображение назначения.

1. Откройте оба входных PDF как объекты [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) и выбрать страницу 1 из каждого документа.
1. Вызовите [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) для получения объекта [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Сгенерируйте изображение различий с помощью DifferenceToImage(), используя красный цвет для изменений и белый для фона.
1. Сохраните изображение различий в формате PNG.
1. Получите изображение назначения с помощью GetDestinationImage() и сохранить его в формате PNG.
1. Выпустите результат сравнения с помощью Dispose().

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## Сравнение конкретных страниц бок о бок

Сравните первую страницу каждого PDF и сохраните помеченные страницы в выходном PDF. Оба входных документа должны содержать как минимум одну страницу.

Индексы коллекции страниц начинаются с 1. Измените выбранные индексы, чтобы сравнить другую пару страниц. Откройте вывод в двухстраничном виде, чтобы просмотреть пару бок о бок.

1. Откройте оба входных PDF как объекты [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Включите дополнительные метки изменений и установите [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) в режим IgnoreSpaces.
1. Выберите страницу 1 из каждого документа.
1. Передайте выбранные страницы, путь вывода и параметры в [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## Сравнение полных PDF-документов графически

Создать отчет PDF, который выделяет графические различия между двумя документами. Настройте чувствительность сравнения, цвет выделения и разрешение рендеринга перед созданием отчёта.

1. Откройте оба входных PDF как объекты [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Установите порог сравнения на 3,0 процента и цвет выделения — синий.
1. Установите разрешение 300 dpi с помощью [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
1. Вызовите [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) с обоими документами и путем к выходному файлу.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## Сравнение полных документов бок о бок

Сравните два файла PDF-страницу за страницей и сохраните отмеченные результаты в один файл PDF. Вывод чередует страницы из первого и второго документа.

1. Откройте оба входных PDF как объекты [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Включите дополнительные метки изменений и установите [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) в режим IgnoreSpaces.
1. Передайте оба документа, путь вывода и параметры в [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Откройте полученный PDF в двухстраничном виде, чтобы сравнить соответствующие страницы бок о бок.

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
