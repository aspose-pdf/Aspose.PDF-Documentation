---
title: "Преобразование GIF, CDR и растрового EMF в PDF на C++"
linktitle: "Преобразование дополнительных изображений в PDF"
type: docs
weight: 65
url: /ru/cpp/convert-additional-images-to-pdf/
description: "Создание PDF-файлов из GIF и CDR-файлов или растровое преобразование EMF в PNG перед размещением на странице PDF."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт GIF, CDR и растрового EMF в PDF с использованием C++"
Abstract: "Поместите GIF-файл внутрь фиксированного прямоугольника страницы, загрузите CDR с выделенными параметрами или растеризуйте EMF в PNG-поток до создания PDF. Данные примеры дополняют существующее руководство по преобразованию изображений."
---

Создание PDF-файлов из GIF и CDR-файлов или растровое преобразование EMF в PNG перед размещением на странице PDF.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Дополнительную информацию о преобразовании BMP, JPEG, PNG, прямом размещении EMF, DICOM, TIFF, CGM и SVG см. в разделе [Преобразование изображений в PDF](/pdf/ru/cpp/convert-images-format-to-pdf/).

## Преобразование GIF в PDF

Поместите GIF-файл на новую страницу PDF внутри фиксированного прямоугольника (0, 0, 595, 842). В данном примере не осуществляется перебор кадров анимации.

1. Создайте пустой файл [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Вызовите [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) с путем к входному файлу и объектом [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/), охватывающим область (0, 0, 595, 842).
1. Сохраните PDF.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## Преобразование CDR в PDF

Загрузите файл CorelDRAW с помощью CdrLoadOptions и сохраните полученный документ как PDF.

1. Создайте [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/).
1. Загрузите `inputFile` в [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с помощью параметров загрузки.
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Преобразуйте EMF в растровое изображение перед созданием PDF

Отрендерьте EMF с помощью библиотеки C++ для рисования, закодируйте битмап как PNG в памяти и добавьте этот поток в PDF изображение. Этот рабочий процесс преобразует исходный файл в растровый, а не сохраняет векторный контент.

1. Загрузите EMF с помощью System::Drawing::Image::FromFile() и создайте битмап.
1. Сохраните битмап как PNG в MemoryStream и сбросьте его позицию в ноль.
1. Создайте PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), назначьте поток PNG с помощью Image::set_ImageStream(), и добавьте изображение на новую страницу.
1. Сохраните PDF, пока поток изображения остается доступным.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
