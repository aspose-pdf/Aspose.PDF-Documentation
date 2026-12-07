---
title: 在 C++ 中将 PDF 转换为其他文件格式
linktitle: 将 PDF 转换为其他格式
type: docs
weight: 90
url: /zh/cpp/convert-pdf-to-other-files/
description: 将 PDFs 导出为 EPUB、TeX、文本、XPS、XML、Markdown 和 MobiXML。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 将 PDF 导出为其他格式
Abstract: 使用特定格式的保存选项或 SaveFormat 值导出 PDF。文本示例仅处理第 1 页，而 XML 示例则需要标记的 PDF 输入。
aliases:
    - "/zh/cpp/convert-pdf-to-other-formats/"
---

将 PDFs 导出为 EPUB、TeX、文本、XPS、XML、Markdown 和 MobiXML。

在运行这些函数之前，请配置 Aspose.PDF for C++ SDK。传入已有的输入文件和可写的目标路径；请先创建所有必需的输出目录。每个函数都是独立的示例，其选项不会传递到其他示例。

## 将 PDF 转换为 EPUB

使用 SaveFormat::Epub 与 SDK 的默认 EPUB 导出设置。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 选择下面显示的 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 导出文档。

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

## 将 PDF 转换为 TeX

使用 TeXSaveOptions 保存 PDF。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 方式打开输入的 PDF。
1. 创建 [TeXSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/texsaveoptions/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), 保存结果，并传递输出路径和选项。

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

## 导出第一页的文本

使用 TextDevice 将仅第 1 页处理到输出流中。输入必须至少包含一页；此示例不从后续页面提取文本。

1. 打开输入 PDF 并创建一个 [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)。
1. 在创建模式下打开输出 FileStream。
1. 将 Pages[1] 和流传递给 [TextDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/textdevice/)::Process(),，然后关闭流。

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

## 将 PDF 转换为 XPS

在保存之前，将 XpsSaveOptions::UseEmbeddedTrueTypeFonts 设置为 true。

1. 打开输入 PDF 为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建 [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/)。
1. 将 `UseEmbeddedTrueTypeFonts` 设置为 `true`，位于 [XpsSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/xpssaveoptions/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), 保存结果，传递输出路径和选项。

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

## 将标记的 PDF 转换为 XML

使用 SaveFormat::Xml 处理带有标签的 PDF 输入。这是一个文档导出示例，而不是 OCR 工作流或任意 XML 架构映射。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 请选择下面显示的 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 导出文档。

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

## 将 PDF 转换为 Markdown

在 MarkdownSaveOptions 中，将 ResourcesDirectoryName 设置为 images，将 UseImageHtmlTag 设置为 true。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建 [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/)。
1. 将 `ResourcesDirectoryName` 设置为 `u"images"`，在 [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/)。
1. 将 `UseImageHtmlTag` 设置为 `true`，在 [MarkdownSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/markdownsaveoptions/) 中。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/), 保存结果，并传递输出路径和选项。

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

## 将 PDF 转换为 MobiXML

使用 SaveFormat::MobiXml 导出 MobiXML 内容。

1. 将 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 选择下面显示的 [SaveFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/saveformat/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 导出文档。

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

## 相关转换指南

- [PDF 转换 ](/pdf/zh/cpp/converting/)
