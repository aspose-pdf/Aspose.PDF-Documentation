---
title: "将 PDF 转换为 C++ 中的 HTML"
linktitle: "将 PDF 转换为 HTML"
type: docs
weight: 30
url: /zh/cpp/convert-pdf-to-html/
description: "导出 PDF 为 HTML，并配置图像文件夹、页面分割、SVG 图形、背景图像、正文标记、文本和图层。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 PDF 导出为 HTML"
Abstract: "配置 HtmlSaveOptions，用于页面分割、资源目录、压缩的 SVG 图形和 PNG 页面背景。其他变体可导出仅正文标记、透明文本和标记内容作为图层。"
---

导出 PDF 为 HTML，并配置图像文件夹、页面分割、SVG 图形、背景图像、正文标记、文本和图层。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

## 使用默认 HTML 选项将 PDF 转换

创建 HtmlSaveOptions 并使用其默认的 HTML 导出设置保存文档。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 选择图片文件夹

将 SpecialFolderForAllImages 设置为位于输出文件旁边的 html_images 目录。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 将 `SpecialFolderForAllImages` 设置为上述 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中描述的相对于输出的目录。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 选择 SVG 文件夹

将 SpecialFolderForSvgImages 设置为位于输出文件旁边的 html_svg 目录。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 将 `SpecialFolderForSvgImages` 设置为上述 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中描述的相对于输出的目录。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 压缩 SVG 图形

设置为 html_svg_compressed，位于输出文件旁边，并启用 CompressSvgGraphicsIfAny。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `CompressSvgGraphicsIfAny` 设置为 `true`。
1. 将 `SpecialFolderForSvgImages` 设置为上述 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中描述的相对于输出的目录。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 按页面拆分 HTML 输出

启用 SplitIntoPages 以生成特定页面的 HTML 输出。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `SplitIntoPages` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 为位图图像使用 PNG 页面背景

将 RasterImagesSavingMode 设置为 AsEmbeddedPartsOfPngPageBackground。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `RasterImagesSavingMode` 设置为 `HtmlSaveOptions::RasterImagesSavingModes::AsEmbeddedPartsOfPngPageBackground`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 仅导出正文内容

将 HtmlMarkupGenerationMode 设置为 WriteOnlyBodyContent 并启用 SplitIntoPages。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `SplitIntoPages` 设置为 `true`。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `HtmlMarkupGenerationMode` 设置为 `HtmlSaveOptions::HtmlMarkupGenerationModes::WriteOnlyBodyContent`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 保留透明文本

启用 SaveTransparentTexts 和 SaveShadowedTextsAsTransparentTexts。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `SaveTransparentTexts` 设置为 `true`。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `SaveShadowedTextsAsTransparentTexts` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 将标记内容转换为图层

为 HTML 导出启用 ConvertMarkedContentToLayers。

1. 以 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 形式打开输入的 PDF。
1. 创建 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/)。
1. 在 [HtmlSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlsaveoptions/) 中将 `ConvertMarkedContentToLayers` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传入输出路径及选项。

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

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
