---
title: 在 C++ 中将其他文件格式转换为 PDF
linktitle: 将其他文件格式转换为 PDF
type: docs
weight: 80
url: /zh/cpp/convert-other-files-to-pdf/
description: 使用 Aspose.PDF for C++ 将文本、LaTeX、Markdown、PostScript、XPS 和 XML 与 XSL-FO 样式表一起转换为 PDF。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中从文本、LaTeX、Markdown 和 XPS 生成 PDF
Abstract: 了解如何使用 Aspose.PDF for C++ 从普通或预格式化文本、LaTeX、Markdown、PostScript、XPS 和 XML 创建 PDF。这些示例涵盖了分页、定制 PostScript 字体文件夹以及使用 XSL-FO 样式表的 XML 转换。
aliases:
    - "/zh/cpp/create-a-hello-world-pdf-document-through-xml-and-xslt/"
    - "/zh/cpp/generate-pdf-from-xml"
    - "/zh/cpp/supported-xml-schema/"
    - "/zh/cpp/working-with-xml/"
---

使用 Aspose.PDF for C++ 从文本、标记和页面描述格式创建 PDF 文档。使用针对 LaTeX、Markdown、PostScript、XPS 和 XML 的特定加载选项以及 XSL-FO 样式表，或从文本文件构建 PDF 段落。

## 将纯文本转换为 PDF

读取整个文本文件并将其内容放入 PDF 文本片段中。

1. 使用 System::IO::File::ReadAllText() 读取输入文件。
1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并使用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 添加页面。
1. 创建一个包含该文本的 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 将片段添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 转换带有分页符的预格式化文本

逐行处理文本文件，使用等宽字体并使用显式换页符标记。

确保系统中有 Courier New 字体。以换页符开头的行被视为分页标记；该行上的其他任何文本将不被添加。在此类标记处，如果页数已经大于 3，则停止处理。

1. 使用 System::IO::File::ReadAllLines() 读取输入文件。
1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并使用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 添加一页。
1. 通过 [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) 设置左右边距并配置 12 磅 Courier New 字体。
1. 遍历这些行并检查是否以换页符字符开头。
1. 在发现换页标记时，添加一页并重新应用格式，但需遵守源的页数限制。
1. 对于其他行，向页面添加一个 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 LaTeX 转换为 PDF

使用特定格式选项加载 LaTeX 源文件并将其另存为 PDF。

1. 创建 [TeXLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texloadoptions/)。
1. 使用输入文件路径和加载选项构造一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 Markdown 转换为 PDF

使用特定格式选项加载 Markdown 源文件并将其另存为 PDF。

1. 创建 [MdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/mdloadoptions/)。
1. 使用输入文件路径和加载选项构造一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 PostScript 转换为 PDF

使用特定格式选项加载 PostScript 源文件并将其另存为 PDF。

1. 创建 [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)。
1. 使用输入文件路径和加载选项构建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 使用自定义字体文件夹转换 PostScript

在加载 PostScript 文件时提供字体搜索文件夹

将示例 Windows 文件夹路径替换为您系统上可用的目录。源文件名和函数保留了提供示例中的拼写错误 “avdanced”。

1. 创建 [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)。
1. 创建一个包含字体文件夹路径的数组。
1. 将该数组赋给 FontsFolders。
1. 使用输入路径和选项构建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 XPS 转换为 PDF

使用特定格式的选项加载 XPS 源并将其保存为 PDF。

1. 创建 [XpsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpsloadoptions/)。
1. 使用输入文件路径和加载选项构造一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

<a id="convert-xml-with-an-xsl-fo-stylesheet"></a>

## 使用 XSL-FO 样式表转换 XML

通过 XslFoLoadOptions 使用伴随的 XSLT 样式表加载 XML。

提供 XML 及其相应的 XSLT 文件。路径替换要求小写的 .xml；解析错误被配置为立即抛出异常。

1. 通过将输入路径中的 .xml 替换为 .xslt 来获取样式表路径。
1. 使用样式表路径创建 [XslFoLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xslfoloadoptions/)。
1. 将 ParsingErrorsHandlingType 设置为 ThrowExceptionImmediately。
1. 从 XML 路径和选项构造 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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
