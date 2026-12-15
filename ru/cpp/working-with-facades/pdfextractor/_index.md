---
title: "Извлечение текста, изображений и вложений из PDF на C++"
linktitle: "Класс PdfExtractor"
type: docs
weight: 80
url: /ru/cpp/pdfextractor-class/
description: "Проверить доступность содержимого и извлечь текст страниц, изображения и вложенные файлы с помощью фасадных API, используя Aspose.PDF for C++."
lastmod: "2026-12-15"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Извлечь PDF содержимое и вложения на C++"
Abstract: "Использовать PdfExtractor для извлечения текста, ресурсов изображений и встроенных вложений. Примеры демонстрируют выбор страниц, режимы извлечения, вывод в поток и проверку наличия содержимого."
---

Использовать [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) для проверки доступности содержимого и извлечения текста страниц, изображений и файлов-вложений с помощью фасадных API.

Создайте записываемую папку outputDir перед запуском примеров, в которые производится запись. Примеры с выбором страниц требуют страницы 2 или страницы с 2 по 3. Извлечение извлекает уже существующее содержимое; извлечение текста не выполняет оптическое распознавание символов (OCR).

Фрагменты кода представляют собой независимые примеры функций со своими подключаемыми модулями SDK и пространствами имен примеров. Настройте SDK Aspose.PDF for C++, предоставьте входные ресурсы, на которые ссылается пример, и укажите пути для записи вывода. В примерах сохраняются имена полей источника, индексы страниц, координаты и параметры.

## Рабочие процессы PdfExtractor

- [Проверить, содержит ли PDF текст или изображения](#check-if-pdf-contains-text-or-images)
- [Извлечь вложения](#extract-attachments)
- [Извлечь изображения (режим извлечения изображений)](#extract-images-image-extraction-mode)
- [Извлечь изображения с определённой страницы](#extract-images-particular-page)
- [Извлечь изображения из диапазона страниц](#extract-images-range-pages)
- [Извлечь изображения из всех потоков PDF](#extract-images-whole-pdf-streams)
- [Извлечь изображения из всего PDF](#extract-images-whole-pdf)
- [Режим извлечения текста](#extract-text-extraction-mode)
- [Извлечь текст](#extract-text)

## Проверка наличия текста или изображений в PDF {#check-if-pdf-contains-text-or-images}

Начать извлечение текста и изображений и вывести сообщение о том, содержит ли PDF какой-либо тип содержимого.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте извлечение текста с помощью [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Проверьте наличие другой страницы текста с помощью [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Выведите результаты или диагностические сообщения, показанные в примере.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CheckIfPdfContainsTextOrImages(String inputFile)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractText();
		auto containsText = pdfExtractor->HasNextPageText();

		pdfExtractor->ExtractImage();

		auto containsImage = pdfExtractor->HasNextImage();

		String content = containsText ? (containsImage ? u"both text and image" : u"text only")
			: (containsImage ? u"image only" : u"neither text nor image");
		std::cout << "PDF contains " << content << std::endl;
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение вложений {#extract-attachments}

Извлечение вложений и запись их в outputDir, когда указаны имена вложений.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте извлечение вложений с помощью [PdfExtractor::ExtractAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractattachment/).
1. Считайте имена вложений с помощью [PdfExtractor::GetAttachNames()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachnames/).
1. Запишите вложения с [PdfExtractor::GetAttachment()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getattachment/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ExtractAttachments(String inputFile, String outputDir)
	{
		auto pdfExtractor = MakeObject<PdfExtractor>();

		pdfExtractor->BindPdf(inputFile);

		pdfExtractor->ExtractAttachment();

		if (pdfExtractor->GetAttachNames()->get_Count() > 0)
		{
			pdfExtractor->GetAttachment(outputDir);
		}
	}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение изображений (режим извлечения изображений) {#extract-images-image-extraction-mode}

Выбор режима DefinedInResources и запись извлеченных изображений в виде пронумерованных файлов PNG.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Настройте режим извлечения изображений через [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) с использованием примерных значений.
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Сохраните каждое изображение с помощью [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/ExtractImageMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesImageExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractImageMode(ExtractImageMode::DefinedInResources);
    pdfExtractor->ExtractImage();

    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.png");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Png());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение изображений с определённой страницы {#extract-images-particular-page}

Извлечь изображения со страницы 2 и сохранить их в виде пронумерованных файлов JPEG.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Задайте начальную страницу через [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) с использованием примеров значений.
1. Установите конечную страницу с помощью [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/), используя приведённые примеры значений.
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Сохраните каждое изображение с помощью [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesParticularPage(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(2);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение изображений из диапазона страниц {#extract-images-range-pages}

Извлечь изображения со страниц 2 по 3 и сохранить их в виде пронумерованных файлов JPEG.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Задайте начальную страницу через [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/) с использованием примеров значений.
1. Установите конечную страницу с помощью [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/), используя приведённые примеры значений.
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Сохраните каждое изображение с помощью [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesRangePages(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_StartPage(2);
    pdfExtractor->set_EndPage(3);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение изображений из всех потоков PDF {#extract-images-whole-pdf-streams}

Извлечь изображения из PDF и сохранить каждое изображение JPEG через поток файлов.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Сохраните каждое изображение с помощью [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDFStreams(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        index++;

        auto outputFile = (outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg");
        auto outputImage = System::IO::File::Create(outputFile);

        pdfExtractor->GetNextImage(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение изображений из всех PDF {#extract-images-whole-pdf}

Извлечь изображения из PDF непосредственно в пронумерованные пути JPEG.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте извлечение изображений с помощью [PdfExtractor::ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extractimage/).
1. Выполните проверку на наличие дополнительного изображения с помощью [PdfExtractor::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextimage/).
1. Сохраните каждое изображение с помощью [PdfExtractor::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextimage/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractImagesWholePDF(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractImage();
    int index = 0;

    while (pdfExtractor->HasNextImage())
    {
        ++index;
        pdfExtractor->GetNextImage((outputDir + u"/" + String::Format(u"{0}", index) + u"_out.jpg"));
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Режим извлечения текста {#extract-text-extraction-mode}

Установить режим извлечения в числовое значение 1 и записать текст с каждой извлеченной страницы в отдельный файл.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Установите режим извлечения текста с помощью [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/), используя примеры значений.
1. Подготовьте извлечение текста с помощью [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Проверьте наличие другой страницы текста с помощью [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Запишите текст каждой страницы с помощью [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractTextExtractionMode(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->set_ExtractTextMode(1);
    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText(
            (outputDir + u"/" + String(u"sample") + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```

## Извлечение текста {#extract-text}

Записать извлеченный текст страниц в именованные текстовые файлы.

1. Создайте [PdfExtractor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/).
1. Привяжите вход PDF к [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Подготовьте извлечение текста с помощью [PdfExtractor::ExtractText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/extracttext/).
1. Проверьте наличие другой страницы текста с помощью [PdfExtractor::HasNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/hasnextpagetext/).
1. Запишите текст каждой страницы с помощью [PdfExtractor::GetNextPageText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfextractor/getnextpagetext/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfExtractor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_Extractor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ExtractText(String inputFile, String outputDir)
{
    auto pdfExtractor = MakeObject<PdfExtractor>();

    pdfExtractor->BindPdf(inputFile);

    pdfExtractor->ExtractText();

    int pageNumber = 1;
    while (pdfExtractor->HasNextPageText())
    {
        pdfExtractor->GetNextPageText((outputDir + u"/" + String::Format(u"{0}", pageNumber) + u".txt"));
        pageNumber++;
    }
}
} // namespace  Facades::Examples::PDF_Extractor
```
