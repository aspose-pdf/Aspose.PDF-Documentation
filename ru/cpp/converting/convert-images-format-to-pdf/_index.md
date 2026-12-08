---
title: "Преобразование форматов изображений в PDF на C++"
linktitle: "Преобразование изображений в PDF"
type: docs
weight: 60
url: /ru/cpp/convert-images-format-to-pdf/
description: "Преобразуйте изображения BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM и SVG в PDF на C++ с помощью Aspose.PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создавайте PDF-документы из растровых и векторных изображений на C++"
Abstract: "Изучите, как преобразовывать изображения BMP, JPEG, PNG, EMF, DICOM, TIFF, CGM и SVG в PDF с помощью Aspose.PDF for C++. Примеры используют размещение изображений или специфические параметры загрузки формата и демонстрируют настройку размеров страницы из JPEG и SVG."
---

Преобразуйте файлы изображений в PDF-документы с помощью Aspose.PDF for C++. В этих примерах изображения размещаются на PDF-страницах или загружаются векторные форматы с помощью специальных параметров. Также рассматриваются настройки размера страницы SVG и размеры страниц, полученные из JPEG-битмапа.

## Преобразование BMP в PDF

Разместите BMP-изображение на странице в новом документе PDF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и установите его свойство File на путь к входному изображению.
1. Добавьте изображение в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Преобразование JPEG в PDF

Разместите JPEG-изображение на странице в новом документе PDF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и установите его свойство File на путь к входному изображению.
1. Добавьте изображение в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Установка размеров страницы из JPEG PDF

Используйте битмап для получения размеров JPEG и настройте PDF размер страницы и отступы.

Источник добавляет один и тот же объект изображения дважды; он сохраняется ниже, а не корректируется тихо. Проверьте результат, если вам нужна одна позиция изображения. Размеры пикселей битмапа назначаются напрямую на PDF размеры страницы; в примере не рассчитывается размер страницы из DPI изображения.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Откройте файл изображения и создайте System::Drawing::Bitmap.
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и добавьте его в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Установите высоту и ширину [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) на основе размеров битмапа.
1. Установите все поля страницы в ноль.
1. Добавьте изображение в коллекцию абзацев снова, как показано в предоставленном исходном коде.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## Преобразование PNG в PDF

Разместите PNG-изображение на странице в новом документе PDF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и установите его свойство File на путь к входному изображению.
1. Добавьте изображение в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## Преобразование EMF в PDF

Разместите EMF-изображение на странице в новом документе PDF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и установите его свойство File на путь к входному изображению.
1. Добавьте изображение в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## Преобразование DICOM в PDF {#convert-dicom-to-pdf}

Разместите DICOM-изображение на странице в новом документе PDF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и установите его свойство File на путь к DICOM.
1. Установите FileType в ImageFileType::Dicom.
1. Добавьте изображение в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## Преобразование TIFF в PDF через поток

Загрузить битмап TIFF и передать его данные изображения в PDF изображение через поток памяти.

Пример создает одну PDF-страницу и не итерирует по кадрам TIFF. Это не пример экспорта каждого кадра многокадрового TIFF.

1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Откройте входной TIFF как поток для чтения и создайте System::Drawing::Bitmap.
1. Создайте [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) и System::IO::MemoryStream.
1. Сохраните изображение в поток памяти с кодировкой TIFF.
1. Установите ImageStream изображения и добавьте его в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## Преобразование CGM в PDF

Загрузите исходный файл CGM с параметрами, специфичными для формата, и сохраните его как PDF.

1. Создайте [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Преобразование SVG в PDF {#convert-svg-to-pdf}

Загрузите исходный SVG с параметрами, специфичными для формата, и сохраните его в виде PDF.

1. Создайте [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Преобразование SVG с изменением размера страницы

Включите автоматическое изменение размера страницы и выберите движок конвертации SVG, используемый в приведенном примере.

1. Создайте [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. Установите AdjustPageSize в true.
1. Установите ConversionEngine в SvgLoadOptions::ConversionEngines::NewEngine.
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) из SVG-пути и параметров.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
