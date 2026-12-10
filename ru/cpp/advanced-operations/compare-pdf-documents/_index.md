---
title: "Сравнение документов PDF в C++"
linktitle: "Сравнение PDF"
type: docs
weight: 130
url: /ru/cpp/compare-pdf-documents/
description: "Сравнение страниц PDF и всего документа в C++ со сторонним выводом PDF, графическими отчетами и растровыми изображениями различий в формате PNG."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Найдите различия между страницами и документами PDF в C++"
Abstract: "Узнайте, как сравнивать выбранные страницы или целые документы PDF с помощью Aspose.PDF for C++. Используйте построчное сравнение, графические отчёты PDF в формате PNG и изображения для проверки различий."
---

Aspose.PDF for C++ предоставляет API для сравнения выбранных страниц PDF или целых документов. Используйте [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) для сравнения помеченных пар страниц и [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) для выявления различий на основе изображений и создания графических отчётов PDF.

В следующих примерах используются пути входных и выходных файлов. Перед запуском функций настройте проект так, чтобы он включал и подключал Aspose.PDF for C++, а также создайте выходные каталоги.

## Сравнение страниц и экспорт изображений различий

Экспорт графических различий между первой страницей каждого входного PDF в виде изображения PNG. В примере также сохраняется реконструированное целевое изображение.

1. Открытие обоих входных PDF-файлов в виде объектов [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создание [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) и выбор страницы 1 из каждого документа.
1. Вызов [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) для получения объекта [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Генерация изображения различий с помощью DifferenceToImage(), где изменения выделяются красным цветом, а фон — белым.
1. Сохраните изображение различий в формате PNG.
1. Получите целевое изображение с помощью метода GetDestinationImage() и сохраните его в формате PNG.
1. Освободите результат сравнения с помощью метода Dispose().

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

## Сравнение выбранных страниц рядом друг с другом

Сравните первую страницу каждой PDF и сохраните помеченные страницы в выходном PDF. Оба входных документа должны содержать как минимум одну страницу.

Индексы коллекции страниц начинаются с 1. Измените выбранные индексы, чтобы сравнить другую пару страниц. Откройте выходной файл в режиме двухстраничного просмотра, чтобы проверить пару бок о бок.

1. Открытие обоих входных PDF-файлов в виде объектов [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Включите дополнительные маркеры изменений и установите [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) в значение IgnoreSpaces.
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

Создайте PDF отчет, в котором подчеркиваются графические различия между двумя документами. Настройте чувствительность сравнения, цвет выделения и разрешение рендеринга перед созданием отчета.

1. Открытие обоих входных PDF-файлов в виде объектов [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/).
1. Установите порог сравнения на 3,0 процента и цвет выделения — синий.
1. Установите разрешение 300 точек на дюйм с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/).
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

Сравнение двух файлов PDF постранично и сохранение выделенных результатов в один файл PDF. Выходной файл содержит страницы первого и второго документа поочередно.

1. Открытие обоих входных PDF-файлов в виде объектов [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).
1. Включите дополнительные маркеры изменений и установите [ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) в значение IgnoreSpaces.
1. Передача обоих документов, пути выходного файла и параметров в [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).
1. Открытие полученного файла PDF в режиме двухстраничного просмотра для одновременного анализа соответствующих страниц бок о бок.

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
