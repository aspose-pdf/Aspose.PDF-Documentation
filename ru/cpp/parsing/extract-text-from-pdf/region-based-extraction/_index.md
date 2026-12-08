---
title: "Извлечение текста на основе регионов в C++"
linktitle: "Извлечение на основе регионов"
type: docs
weight: 20
url: /ru/cpp/region-based-extraction/
description: "Извлеките текст из прямоугольника страницы и проверьте пример предоставленной геометрии абзаца с помощью Aspose.PDF for C++."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлеките PDF Текст внутри прямоугольника страницы в C++"
Abstract: "Узнайте, как ограничить извлечение текста PDF в прямоугольник на выбранной странице с помощью Aspose.PDF for C++. Настройте TextSearchOptions и LimitToPageBounds, затем используйте TextAbsorber для записи текста области в файл."
---

## Извлечение текста из прямоугольника

Ограничение извлечения на заданную область на выбранной странице.

Предоставьте корректный номер страницы и прямоугольник в системе координат страницы.

1. Откройте входной PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) и [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) с использованием предоставленного [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/).
1. Включите ограничение по границам страницы и назначьте параметры поиска.
1. Выберите номер страницы и вызовите Accept() с абсорбером.
1. Запишите извлеченный текст в выходной файл.

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
