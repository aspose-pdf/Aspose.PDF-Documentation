---
title: "Преобразование PDF в HTML на C++"
linktitle: "Преобразование PDF в HTML"
type: docs
weight: 30
url: /ru/cpp/convert-pdf-to-html/
description: "Экспортировать PDF в HTML и настроить папки изображений, разбиение страниц, SVG-графики, фоновые изображения, оформление тела, текст и слои."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в HTML с использованием C++"
Abstract: "Настройте HtmlSaveOptions для разделения страниц, каталогов ресурсов, сжатых SVG-график и фонов страниц PNG. Дополнительные варианты экспортируют только разметку тела, прозрачный текст и выделенный контент как слои."
---

Экспортировать PDF в HTML и настроить папки изображений, разбиение страниц, SVG-графики, фоновые изображения, оформление тела, текст и слои.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Конвертация PDF с помощью стандартных HTML-опций

Создайте HtmlSaveOptions и сохраните документ с его стандартными настройками экспорта в HTML.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Выберите папку с изображениями

Установите SpecialFolderForAllImages в каталог html_images, расположенный рядом с выходным файлом.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SpecialFolderForAllImages` в каталог, относительно выходного файла, описанный выше в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForAllImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_images");
		document->Save(outputFile, options);
	}
}
```

## Выберите каталог SVG

Установите SpecialFolderForSvgImages в каталог html_svg, расположенный рядом с выходным файлом.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SpecialFolderForSvgImages` в каталог, относительно выходного файла, описанный выше в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlExternalSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg");
		document->Save(outputFile, options);
	}
}
```

## Сжимать SVG-графику

Установите SpecialFolderForSvgImages в каталог html_svg_compressed, расположенный рядом с выходным файлом, и включите CompressSvgGraphicsIfAny.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `CompressSvgGraphicsIfAny` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SpecialFolderForSvgImages` в каталог, относительно выходного файла, описанный выше в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlCompressedSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SpecialFolderForSvgImages = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"html_svg_compressed");
		options->set_CompressSvgGraphicsIfAny(true);
		document->Save(outputFile, options);
	}
}
```

## Разделять HTML-выход по страницам

Включите SplitIntoPages для получения HTML-выходных данных, специфичных для страниц.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SplitIntoPages` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlSplitPages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Использование png-фоновых страниц для растровых изображений

Установите RasterImagesSavingMode в AsEmbeddedPartsOfPngPageBackground.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `RasterImagesSavingMode` в `HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlPngBackground(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->RasterImagesSavingMode = HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground;
		document->Save(outputFile, options);
	}
}
```

## Экспорт только содержимого основной части документа

Установите HtmlMarkupGenerationMode в WriteOnlyBodyContent и включите SplitIntoPages.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SplitIntoPages` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `HtmlMarkupGenerationMode` в `HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlBodyContent(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->HtmlMarkupGenerationMode = HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent;
		options->set_SplitIntoPages(true);
		document->Save(outputFile, options);
	}
}
```

## Сохранять прозрачный текст

Включить SaveTransparentTexts и SaveShadowedTextsAsTransparentTexts.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SaveTransparentTexts` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `SaveShadowedTextsAsTransparentTexts` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlTransparentText(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->SaveTransparentTexts = true;
		options->SaveShadowedTextsAsTransparentTexts = true;
		document->Save(outputFile, options);
	}
}
```

## Преобразование выделенного контента в слои

Включить ConvertMarkedContentToLayers для экспорта в HTML.

1. Откройте входной PDF в формате [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Установите `ConvertMarkedContentToLayers` в `true` в [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/).
1. Сохраните результат с помощью [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передавая путь для вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/HtmlSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToHtmlLayers(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<HtmlSaveOptions>();
		options->set_ConvertMarkedContentToLayers(true);
		document->Save(outputFile, options);
	}
}
```

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
