---
title: "Преобразование других форматов файлов в PDF на C++"
linktitle: "Преобразование других форматов файлов в PDF"
type: docs
weight: 80
url: /ru/cpp/convert-other-files-to-pdf/
description: "Преобразуйте текст, LaTeX, Markdown, PostScript, XPS и XML с помощью XSL-FO стилей в PDF с помощью Aspose.PDF for C++."
lastmod: "2026-12-10"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Создавайте PDF-файлы из текста, LaTeX, Markdown и XPS на C++"
Abstract: "Изучите, как создавать PDF-файлы из обычного или предварительно отформатированного текста, LaTeX, Markdown, PostScript, XPS и XML с помощью Aspose.PDF for C++. Примеры охватывают разрывы страниц, пользовательские папки шрифтов PostScript и преобразование XML с помощью XSL-FO стиля."
---

Создавайте PDF-документы из текста, разметки и форматов описания страниц с помощью Aspose.PDF for C++. Используйте специфические для формата параметры загрузки для LaTeX, Markdown, PostScript, XPS и XML с помощью XSL-FO стиля, или создавайте PDF абзацы из текстовых файлов.

## Преобразование обычного текста в PDF

Считывайте весь текстовый файл и помещайте его содержимое в PDF фрагмент текста.

1. Прочитайте входной файл с помощью System::IO::File::ReadAllText().
1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Создайте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/), содержащий текст.
1. Добавьте фрагмент в коллекцию [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) страницы.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextToPDF(String path_infile, String path_outfile)
{
	String content = System::IO::File::ReadAllText(path_infile);
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto text = MakeObject<TextFragment>(content);
	auto paragraphs = page->get_Paragraphs();
	paragraphs->Add(text);
	document->Save(path_outfile);
}
}
```

## Преобразование предварительно отформатированного текста с разделителями страниц

Обработайте текстовый файл построчно, используя моноширинный шрифт и явные маркеры форм-фидов.

Убедитесь, что шрифт Courier New доступен. Строка, начинающаяся с форм-фидов, рассматривается как маркер разрыва страницы; любой другой текст на этой строке не добавляется. В случае такого маркера обработка прекращается, если количество страниц уже превышает 3.

1. Прочитайте входной файл с помощью System::IO::File::ReadAllLines().
1. Создайте пустой [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) и добавьте страницу с [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Установите левую и правую отступы и настройте шрифт Courier New 12 пунктов через [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/).
1. Проходите по строкам и проверяйте наличие ведущего символа форм-фeed.
1. Добавьте страницу и повторно примените форматирование при обнаружении маркера форм-фeed, с учетом ограничения по количеству страниц в исходнике.
1. Для остальных строк добавьте [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) на страницу.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertTextPreformattedToPdf(String path_infile, String path_outfile)
{
	// Read the text file as array of string
	auto lines = System::IO::File::ReadAllLines(path_infile);

	// Instantiate a Document object by calling its empty constructor
	auto document = MakeObject<Document>();

	// Add a new page in Pages collection of Document
	auto page = document->get_Pages()->Add();

	// Set left and right margins for better presentation
	page->get_PageInfo()->get_Margin()->set_Left(20);
	page->get_PageInfo()->get_Margin()->set_Right(10);
	page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
	page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);

	for (int index = 0; index < lines->get_Length(); index++)
	{
		// check if line contains "form feed" character
		// see https://en.wikipedia.org/wiki/Page_break
		auto line = lines->idx_get(index);
		if (line.StartsWith(u"\x0c"))
		{
			if (document->get_Pages()->get_Count() > 3) break;
			page = document->get_Pages()->Add();
			// Set left and right margins for better presentation
			page->get_PageInfo()->get_Margin()->set_Left(20);
			page->get_PageInfo()->get_Margin()->set_Right(10);
			page->get_PageInfo()->get_DefaultTextState()->set_Font(FontRepository::FindFont(u"Courier New"));
			page->get_PageInfo()->get_DefaultTextState()->set_FontSize(12);
		}
		else
		{
			// Create an instance of TextFragment and
			// pass the line to its constructor as argument
			auto text = MakeObject<TextFragment>(line);

			// Add a new text paragraph in paragraphs collection and pass the TextFragment object
			page->get_Paragraphs()->Add(text);
		}
	}

	// Save resultant PDF file
	document->Save(path_outfile);
}
}
```

## Преобразование LaTeX в PDF

Загрузите исходный LaTeX с опциями, специфичными для формата, и сохраните как PDF.

1. Создайте [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/TeXLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertLaTeXtoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<TeXLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Преобразование Markdown в PDF

Загрузите исходный Markdown с опциями, специфичными для формата, и сохраните его как PDF.

1. Создайте [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/MdLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ConvertMarkdownToPDF(String path_infile, String path_outfile)
{
    auto options = MakeObject<MdLoadOptions>();
    auto document = MakeObject<Document>(path_infile, options);
    document->Save(path_outfile);
}
```

## Преобразование PostScript в PDF

Загрузите исходный PostScript с опциями, специфичными для формата, и сохраните его как PDF.

1. Создайте [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Преобразование PostScript с указанием папок шрифтов

Укажите папки поиска шрифтов при загрузке файла PostScript.

Замените пути к папкам Windows в примере на директории, доступные на вашей системе. Имя исходного файла и функция сохраняют опечатку "avdanced" из предоставленного примера.

1. Создайте [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/).
1. Создайте массив, содержащий пути к папкам шрифтов.
1. Присвойте массив FontsFolders.
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) на основе пути входных данных и параметров.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPostscriptToPDFAvdanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<PsLoadOptions>();
	auto folders = MakeArray<String>({ String(u"E:\\Samples\\Conversion\\Fonts"), String(u"C:\\tmp\\") });

	options->set_FontsFolders(folders);

	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## Преобразование XPS в PDF

Загрузите источник XPS с параметрами, специфичными для формата, и сохраните его как PDF.

1. Создайте [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/).
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) с путем к входному файлу и параметрами загрузки.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XpsLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXPStoPDF(String path_infile, String path_outfile)
	{
		auto options = MakeObject<XpsLoadOptions>();
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```

## Преобразование XML с помощью XSL-FO стиля {#convert-xml-with-an-xsl-fo-stylesheet}

Загрузите XML с помощью сопутствующего XSLT-стиля через XslFoLoadOptions.

Предоставьте как XML, так и соответствующий XSLT-файл. Подстановка путей ожидает нижний регистр .xml; ошибки парсинга настраиваются на немедленное возбуждение исключения.

1. Получите путь к таблице стилей, заменив .xml в пути входных данных на .xslt.
1. Создайте [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/) с путем к таблице стилей.
1. Установите ParsingErrorsHandlingType в ThrowExceptionImmediately.
1. Создайте [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) из пути XML и параметров.
1. Сохраните выходной файл с помощью [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/XslFoLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertXSLFO_to_PDF(String path_infile, String path_outfile)
	{
		String infilenameXSL = path_infile.Replace(u".xml", u".xslt");
		// Instantiate XslFoLoadOption object
		auto options = MakeObject<XslFoLoadOptions>(infilenameXSL);

		// Set error handling strategy
		options->ParsingErrorsHandlingType = XslFoLoadOptions::ParsingErrorsHandlingTypes::ThrowExceptionImmediately;
		// Create Document object
		auto document = MakeObject<Document>(path_infile, options);
		document->Save(path_outfile);
	}
}
```
