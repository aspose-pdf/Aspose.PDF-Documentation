---
title: "Преобразование OFD, EPS и PCL в PDF на C++"
linktitle: "Преобразование OFD, EPS и PCL в PDF"
type: docs
weight: 85
url: /ru/cpp/convert-additional-files-to-pdf/
description: "Загрузите файлы OFD, EPS и PCL с параметрами, специфичными для формата, и сохраните их в виде PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт OFD, EPS и PCL в PDF с использованием C++"
Abstract: "Используйте специализированные параметры загрузки для входных файлов OFD и PCL или параметры загрузки PostScript для EPS. Пример PCL позволяет подавлять ошибки перед сохранением PDF."
---

Загрузите файлы OFD, EPS и PCL с параметрами, специфичными для формата, и сохраните их в виде PDF.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные директории заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

Для текста, LaTeX, Markdown, PostScript, XPS и XML с XSL-FO см. [Конвертация других форматов файлов в PDF](/pdf/ru/cpp/convert-other-files-to-pdf/).

## Преобразование OFD в PDF

Использовать OfdLoadOptions для загрузки документа OFD.

1. Создайте [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/).
1. Загрузите `inputFile` в [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с помощью параметров загрузки.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Преобразование EPS в PDF

Использовать PsLoadOptions для загрузки документа Encapsulated PostScript.

1. Создайте [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Загрузите `inputFile` в [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с помощью параметров загрузки.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Преобразование PCL в PDF

Установите PclLoadOptions::SupressErrors в true перед загрузкой файла PCL. В приведенном примере ошибки преобразования PCL подавляются.

1. Создайте [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Установите `SupressErrors` в `true` в [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/).
1. Загрузите `inputFile` в [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с помощью параметров загрузки.
1. Сохраните результат с [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## Связанные руководства по конвертации

- [Конвертация PDF](/pdf/ru/cpp/converting/)
