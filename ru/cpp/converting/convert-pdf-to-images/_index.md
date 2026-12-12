---
title: "Преобразование PDF в изображения на C++"
linktitle: "Преобразование PDF в изображения"
type: docs
weight: 40
url: /ru/cpp/convert-pdf-to-images/
description: "Отображать PDF-страницы в форматах BMP, GIF, JPEG, PNG или многостраничный TIFF и экспортировать файлы SVG."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в изображения с использованием C++"
Abstract: "Отображать каждую PDF-страницу в номерованных растровых изображениях при 300 DPI или создать один многостраничный TIFF. Дополнительные примеры настраивают шрифт-запасной для PNG и экспортируют SVG без сжатия ZIP."
---

Отображать PDF-страницы в форматах BMP, GIF, JPEG, PNG или многостраничный TIFF и экспортировать файлы SVG.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Отображать каждую PDF-страницу в формате BMP

Отображать все страницы при 300 DPI с помощью BmpDevice. Каждое имя файла дополняется номером страницы (от 1) и расширением .bmp для outputFile; передавайте префикс, например output/page-, а не полное имя файла изображения.

1. Откройте PDF и получите его коллекцию Pages.
1. Создайте устройство изображения с помощью [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите от страницы 1 до общего количества страниц и создавайте отдельный FileStream для каждого выходного файла с номером.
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

## Отрендерьте каждую PDF-страницу в формате GIF

Отрендерьте все страницы с разрешением 300 DPI с помощью GifDevice. Каждое имя файла дополняется номером страницы (начиная с 1) и расширением .gif; передавайте префикс, например output/page-, а не полное имя изображения.

1. Откройте PDF и получите его коллекцию Pages.
1. Создайте устройство изображения с помощью [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите от страницы 1 до общего количества страниц и создавайте отдельный FileStream для каждого выходного файла с номером.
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

## Отрендерьте каждую PDF-страницу в формате JPEG

Рендерить все страницы при 300 DPI с помощью JpegDevice. В каждом имени файла добавляется номер страницы (от 1) и .jpeg к outputFile; передавайте префикс, например output/page-, а не полное имя изображения.

1. Откройте PDF и получите его коллекцию Pages.
1. Создайте устройство изображения с помощью [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите от страницы 1 до общего количества страниц и создавайте отдельный FileStream для каждого выходного файла с номером.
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

## Рендерить каждую PDF-страницу в формате PNG

Рендерить все страницы при 300 DPI с помощью PngDevice. В каждом имени файла добавляется номер страницы (от 1) и .png к outputFile; передавайте префикс, например output/page-, а не полное имя изображения.

1. Откройте PDF и получите его коллекцию Pages.
1. Создайте устройство изображения с помощью [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Проходите от страницы 1 до общего количества страниц и создавайте отдельный FileStream для каждого выходного файла с номером.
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

## Рендерить PNG с запасным шрифтом

Рендерить каждую страницу при 300 DPI после установки RenderingOptions::DefaultFontName в Arial. Убедитесь, что Arial доступен. Имена вывода добавляют номер страницы и .png к outputFile.

1. Откройте PDF и создать [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) с [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300).
1. Создайте [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/), установить DefaultFontName в Arial и назначить эти параметры устройству.
1. Проходите по всем страницам, обрабатывайте каждую страницу в поток PNG с номерами, и закрывайте поток.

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

Отключите CompressOutputToZipArchive и установите TreatTargetFileNameAsDirectory в true. Передайте каталог назначения как outputFile; в этом примере выводится SVG, а не ZIP-архив.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Установите `CompressOutputToZipArchive` в значение `false` в[SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Установите `TreatTargetFileNameAsDirectory` в значение `true` в[SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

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

## Рендеринг всех страниц в один TIFF

Рендеринг страниц с 1 по количество страниц документа в один TIFF при разрешении 300 DPI. Используйте сжатие LZW, стандартную глубину цвета и SkipBlankPages=false, чтобы сохранять пустые страницы.

1. Откройте PDF и создайте [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/).
1. Установите Compression в LZW, Depth в Default и SkipBlankPages в false.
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

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
