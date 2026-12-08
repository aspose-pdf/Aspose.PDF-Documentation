---
title: "Преобразование PDF в изображения в C++"
linktitle: "Преобразование PDF в изображения"
type: docs
weight: 40
url: /ru/cpp/convert-pdf-to-images/
description: "Рендеринг PDF-страниц как BMP, GIF, JPEG, PNG или многостраничный TIFF и экспорт SVG-файлов."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в изображения с использованием C++"
Abstract: "Отображение каждой PDF-страницы в отдельные растровые файлы с нумерацией при 300 DPI или создание одного многопартийного TIFF. Дополнительные примеры настраивают резервный шрифт PNG и экспорт SVG без сжатия ZIP."
---

Рендеринг PDF-страниц как BMP, GIF, JPEG, PNG или многостраничный TIFF и экспорт SVG-файлов.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Отображение каждой PDF-страницы в BMP

Отображение всех страниц при 300 DPI с BmpDevice. Каждое имя файла добавляет номер страницы (начиная с 1) и .bmp к outputFile; передавайте префикс, например output/page-, вместо полного имени файла изображения.

1. Откройте PDF и получить его коллекцию Pages.
1. Создайте устройство изображения с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите по страницам от 1 до общего количества страниц и создавайте отдельный FileStream для каждого нумерованного выходного файла.
1. Вызовите метод Process() устройства для текущей страницы, затем закройте выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Отображайте каждую PDF-страницу как GIF

Отображайте все страницы с разрешением 300 DPI с помощью GifDevice. Каждое имя файла добавляет одиннадцатый номер страницы и .gif к outputFile; передавайте префикс, например output/page-, а не полное имя файла изображения.

1. Откройте PDF и получить его коллекцию Pages.
1. Создайте устройство изображения с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите по страницам от 1 до общего количества страниц и создавайте отдельный FileStream для каждого нумерованного выходного файла.
1. Вызовите метод Process() устройства для текущей страницы, затем закройте выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Отображайте каждую PDF-страницу как JPEG

Отображайте все страницы с разрешением 300 DPI с помощью JpegDevice. Каждое имя файла добавляет одиннадцатый номер страницы и .jpeg к outputFile; передавайте префикс, например output/page-, а не полное имя файла изображения.

1. Откройте PDF и получить его коллекцию Pages.
1. Создайте устройство изображения с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите по страницам от 1 до общего количества страниц и создавайте отдельный FileStream для каждого нумерованного выходного файла.
1. Вызовите метод Process() устройства для текущей страницы, затем закройте выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Рендерить каждую PDF-страницу как PNG

Рендерить все страницы при 300 DPI с помощью PngDevice. Каждый файл имени добавляет один-базовый номер страницы и .png к outputFile; передавайте префикс, такой как output/page- вместо полного имени изображения.

1. Откройте PDF и получить его коллекцию Pages.
1. Создайте устройство изображения с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите по страницам от 1 до общего количества страниц и создавайте отдельный FileStream для каждого нумерованного выходного файла.
1. Вызовите метод Process() устройства для текущей страницы, затем закройте выходной поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Рендерить PNG с резервным шрифтом

Рендерить каждую страницу при 300 DPI после установки RenderingOptions::DefaultFontName в Arial. Убедитесь, что Arial доступен. Имена выходных файлов добавляют номер страницы и .png к outputFile.

1. Откройте PDF и создать [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Создайте [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), установите DefaultFontName в Arial и назначьте эти параметры устройству.
1. Пройдитесь по всем страницам, обработайте каждую страницу в её номерном потоке PNG и закройте поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## Экспорт PDF в SVG

Отключите CompressOutputToZipArchive и установите TreatTargetFileNameAsDirectory в true. Передайте каталог назначения как outputFile; в этом примере SVG-выходной файл пишется вместо ZIP-архива.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Установите `CompressOutputToZipArchive` в `false` в [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Установите `TreatTargetFileNameAsDirectory` в `true` в [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## Отрендерить все страницы в один TIFF

Отрендерить страницы с 1 по количество страниц документа в один TIFF при разрешении 300 DPI. Используйте сжатие LZW, стандартную глубину цвета и SkipBlankPages=false, чтобы сохранить пустые страницы.

1. Откройте PDF и создайте [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Установите сжатие в LZW, глубину в значение по умолчанию и SkipBlankPages в false.
1. Создайте [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) и настройками.
1. Обработайте документ с первой страницы до количества страниц в один выходной поток, затем закройте его.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
