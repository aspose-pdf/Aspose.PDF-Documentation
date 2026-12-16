---
title: "Преобразование PDF в другие форматы на C++"
linktitle: "Преобразование PDF в другие форматы"
type: docs
weight: 90
url: /ru/cpp/convert-pdf-to-other-formats/
description: "Экспортируйте PDF в EPUB, TeX, текст, XPS, XML, Markdown и MobiXML."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспортируйте PDF в другие форматы с использованием C++"
Abstract: "Экспортируйте PDF с форматно-специфичными параметрами сохранения или значениями SaveFormat. Пример текста обрабатывает только первую страницу, а пример XML ожидает ввод с метками PDF."
---

Экспортируйте PDF в EPUB, TeX, текст, XPS, XML, Markdown и MobiXML.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Преобразование PDF в EPUB

Использовать SaveFormat::Epub с настройками экспорта EPUB по умолчанию SDK.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/), показанный ниже.
1. Экспортируйте документ с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToEpub(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::Epub);
	}
}
```

## Преобразование PDF в TeX

Сохранить PDF с помощью TeXSaveOptions.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToTex(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<TeXSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Экспорт текста с первой страницы

Используйте TextDevice для обработки только первой страницы в выходной поток. Входной поток должен содержать хотя бы одну страницу; в этом примере не извлекается текст с последующих страниц.

1. Откройте входной PDF и создайте [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/).
1. Откройте выходной FileStream в режиме создания.
1. Передайте Pages[1] и поток в [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(), затем закройте поток.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TextDevice.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToText(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto device = MakeObject<TextDevice>();
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document->get_Pages()->idx_get(1), output);
	output->Close();
}
}
```

## Преобразование PDF в XPS

Установите XpsSaveOptions::UseEmbeddedTrueTypeFonts в true перед сохранением.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Установите `UseEmbeddedTrueTypeFonts` в значение `true` в[XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsSaveOptions.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXps(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto options = MakeObject<XpsSaveOptions>();
	options->set_UseEmbeddedTrueTypeFonts(true);
	document->Save(outputFile, options);
}
}
```

## Преобразование тегированного PDF в XML

Используйте SaveFormat::Xml с тегированным PDF входом. Это пример экспорта документа, а не рабочий процесс OCR или произвольное XML сопоставление схемы.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/), показанный ниже.
1. Экспортируйте документ с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertPdfToXml(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	document->Save(outputFile, SaveFormat::Xml);
}
}
```

## Преобразование PDF в Markdown

Установите ResourcesDirectoryName в images и UseImageHtmlTag в true в MarkdownSaveOptions.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Установите `ResourcesDirectoryName` в значение `u"images"` в[MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Установите `UseImageHtmlTag` в значение `true` в[MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PdfToMarkdown/MarkdownOptions/MarkdownSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMarkdown(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<MarkdownSaveOptions>();
		options->set_ResourcesDirectoryName(u"images");
		options->set_UseImageHtmlTag(true);
		document->Save(outputFile, options);
	}
}
```

## Преобразование PDF в MobiXML

Используйте SaveFormat::MobiXml для экспорта содержимого MobiXML.

1. Откройте PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Выберите [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/), показанный ниже.
1. Экспортируйте документ с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SaveFormat.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToMobiXml(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		document->Save(outputFile, SaveFormat::MobiXml);
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
