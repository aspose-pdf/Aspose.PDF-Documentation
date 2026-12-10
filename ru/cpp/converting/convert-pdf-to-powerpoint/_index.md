---
title: "Преобразование PDF в PowerPoint на C++"
linktitle: "Преобразование PDF в PowerPoint"
type: docs
weight: 50
url: /ru/cpp/convert-pdf-to-powerpoint/
description: "Экспорт PDF в PPTX с настройками по умолчанию, слайдами на основе изображений или настроенной разрешения изображений."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Экспорт PDF в PowerPoint с использованием C++"
Abstract: "Используйте PptxSaveOptions для экспорта PDF в PowerPoint. Сравните выходные данные по умолчанию с слайдами на основе изображений и отдельной настройкой разрешения изображений."
---

Экспорт PDF в PPTX с настройками по умолчанию, слайдами на основе изображений или настроенной разрешения изображений.

Настройте SDK Aspose.PDF for C++ перед запуском этих функций. Передайте существующий входной файл и путь назначения, который можно записывать; создайте любые необходимые выходные каталоги заранее. Каждая функция является независимым примером, и ее параметры не распространяются на другие примеры.

## Преобразование PDF в PPTX

Сохраните документ с помощью PptxSaveOptions.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## Экспорт слайдов в виде изображений

Установите SlidesAsImages в true, чтобы экспортировать содержимое слайдов в виде изображений.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Установите `SlidesAsImages` в значение `true` в[PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## Установка разрешения изображений в PPTX

Установите ImageResolution в 300. Этот вариант не включает SlidesAsImages.

1. Откройте входной файл PDF как [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Создайте [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Установите `ImageResolution` в значение `300` в[PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/).
1. Сохраните результат с использованием [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), передав путь вывода и параметры.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## Связанные руководства по преобразованию

- [Преобразование PDF](/pdf/ru/cpp/converting/)
