---
title: "Преобразование GIF, CDR и растровых EMF в PDF на C++"
linktitle: "Преобразование дополнительных изображений в PDF"
type: docs
weight: 65
url: /ru/cpp/convert-additional-images-to-pdf/
description: "Создавайте PDF-файлы из GIF и CDR файлов или растеризуйте EMF через PNG перед помещением на страницу PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт GIF, CDR и растеризованного EMF в PDF с использованием C++"
Abstract: "Поместите GIF внутри фиксированного прямоугольника страницы, загрузите CDR с специальными параметрами или растеризуйте EMF в поток PNG перед созданием PDF. Эти примеры дополняют существующее руководство по конвертации изображений."
---

Создавайте PDF-файлы из GIF и CDR файлов или растеризуйте EMF через PNG перед помещением на страницу PDF.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Для BMP, JPEG, PNG, прямого размещения EMF, DICOM, TIFF, CGM и SVG см. [Преобразование изображений в PDF](/pdf/ru/cpp/convert-images-format-to-pdf/).

## Преобразование GIF в PDF

Поместите GIF на одну новую страницу PDF внутри фиксированного прямоугольника (0, 0, 595, 842). Пример не проходит по кадрам анимации.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу.
1. Вызовите [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) с путем входных данных и [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/), охватывающим (0, 0, 595, 842).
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
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Преобразуйте EMF в растровый формат перед созданием PDF

Рендерьте EMF через библиотеку рисования C++, закодируйте битмап как PNG в памяти и добавьте этот поток к изображению PDF. Этот рабочий процесс растеризует исходный контент, а не сохраняет векторные данные.

1. Загрузите EMF с помощью System::Drawing::Image::FromFile() и создайте битмап.
1. Сохраните битмап как PNG в MemoryStream и сбросьте его позицию в ноль.
1. Создайте PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), назначьте PNG-поток с помощью Image::set_ImageStream() и добавьте изображение на новую страницу.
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

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
