---
title: "Добавление текста и изображений на страницы PDF на C++"
linktitle: "Класс PdfFileMend"
type: docs
weight: 90
url: /ru/cpp/pdffilemend-class/
description: "Размещение изображений и форматированного текста на страницах PDF и настройка компоновки или переноса текста с использованием Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Размещение текста и изображений с помощью PDF в C++"
Abstract: "Использование PdfFileMend для размещения изображений и отформатированного текста по явным координатам. Примеры включают настройки компоновки, перенос по словам и размещение текста на нескольких страницах."
---

Использование [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) для размещения изображений и отформатированного текста на страницах PDF с настройкой компоновки или переноса по словам.

В AddImage01–AddImage04 inputFile является путем к изображению, а функция создает новую страницу PDF. Примеры текста принимают путь к PDF. AddText03 добавляет три страницы перед вставкой текста на страницы 1 и 3.

Фрагменты кода представляют собой независимые примеры функций со своими подключаемыми модулями SDK и пространствами имен примеров. Настройте SDK Aspose.PDF for C++, предоставьте входные ресурсы, на которые ссылается пример, и укажите пути для записи вывода. В примерах сохраняются имена полей источника, индексы страниц, координаты и параметры.

## Рабочие процессы PdfFileMend

- [Добавление изображения на новую PDF](#add-an-image-to-a-new-pdf)
- [Добавить изображение с наложением «Умножение»](#add-an-image-with-multiply-blending)
- [Добавить изображение с наложением «Исключение» и фильтрацией Flate](#add-an-image-with-exclusion-blending-and-flate-filtering)
- [Добавить изображение с явно заданными параметрами композиции](#add-an-image-with-explicit-compositing-options)
- [Добавить форматированный текст на страницу](#add-formatted-text-to-a-page)
- [Установить перенос слов для форматированного текста](#set-word-wrapping-for-formatted-text)
- [Добавить текст на несколько страниц](#add-text-to-multiple-pages)

## Добавление изображения в новый PDF {#add-an-image-to-a-new-pdf}

Создать новый PDF с одной страницей и добавить inputFile в виде изображения в прямоугольник (10, 650, 110, 750).

1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Разместите изображение с [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage01(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    mender->AddImage(inputFile, 1, 10, 650, 110, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Добавление изображения с наложением «Умножение» {#add-an-image-with-multiply-blending}

Разместите изображение на новой странице с наложениемMultiply.

1. Настройте смешивание и фильтрацию изображения с помощью [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Разместите изображение с [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage02(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Добавление изображения с наложением «Исключение» и фильтрацией Flate {#add-an-image-with-exclusion-blending-and-flate-filtering}

Разместите изображение на новой странице со смешиванием Исключение и фильтрацией Flate.

1. Настройте смешивание и фильтрацию изображения с помощью [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Разместите изображение с [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Exclusion, ImageFilterType::Flate);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Добавление изображения с явно заданными параметрами композиции {#add-an-image-with-explicit-compositing-options}

Разместите изображение со смешиванием Multiply, фильтрацией Flate и третьим вариантом наложения, установленным в значение false.

1. Настройте смешивание и фильтрацию изображения с помощью [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Разместите изображение с [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage04(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply, ImageFilterType::Flate, false);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Добавление форматированного текста на страницу {#add-formatted-text-to-a-page}

Добавьте текст «Welcome to Aspose!» на страницу 1 в позицию (10, 750).

1. Создайте текстовое содержимое и форматирование с помощью [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Вставьте форматированный текст с [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText01(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Установка переноса слов для форматированного текста {#set-word-wrapping-for-formatted-text}

Добавить форматированный текст на страницу 1 и установить WrapMode (Режим переноса строк) в ByWords (по словам) перед сохранением.

1. Создайте текстовое содержимое и форматирование с помощью [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Вставьте форматированный текст с [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. Установите режим переноса строк через [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/), используя приведённые значения в качестве примера.
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Facades/WordWrapMode.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText02(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);
    mender->set_WrapMode(WordWrapMode::ByWords);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## Добавление текста на несколько страниц {#add-text-to-multiple-pages}

Добавить три страницы к входному файлу PDF и добавить форматированный текст на страницы 1 и 3 внутри заданного прямоугольника.

1. Создайте текстовое содержимое и форматирование с помощью [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Создайте [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/).
1. Создайте или откройте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и подготовьте его страницы, как показано на рисунке.
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Вставьте форматированный текст с [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/).
1. Сохраните полученный PDF с помощью [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->get_Pages()->Add();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    auto pageNums = MakeArray<int32_t>({1, 3});

    float llx = 10;
    float lly = 750;
    float urx = 310;
    float ury = 760;
    mender->AddText(message, pageNums, llx, lly, urx, ury);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```
