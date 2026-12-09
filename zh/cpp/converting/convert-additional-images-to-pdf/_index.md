---
title: "在 C++ 中将 GIF、CDR 和栅格化 EMF 转换为 PDF"
linktitle: "将其他图像转换为 PDF"
type: docs
weight: 65
url: /zh/cpp/convert-additional-images-to-pdf/
description: "从 GIF 和 CDR 文件创建 PDF，或在将 EMF 栅格化为 PNG 后将其放置到 PDF 页面上。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将 GIF、CDR 和栅格化 EMF 导出为 PDF"
Abstract: "将 GIF 放置到固定页面矩形内，使用专用选项加载 CDR，或在创建 PDF 前将 EMF 栅格化为 PNG 流。这些示例是对现有图像转换指南的补充。"
---

从 GIF 和 CDR 文件创建 PDF，或在将 EMF 栅格化为 PNG 后将其放置到 PDF 页面上。

在运行这些函数之前，配置 Aspose.PDF for C++ SDK。传入一个现有输入文件和可写入的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

适用于 BMP、JPEG、PNG；若需直接嵌入 EMF、DICOM、TIFF、CGM 和 SVG，请参阅 [将图像转换为 PDF](/pdf/zh/cpp/convert-images-format-to-pdf/)。

## 将 GIF 转换为 PDF

将 GIF 放置在一个新的 PDF 页面上，位置为固定矩形 (0, 0, 595, 842)。本示例未遍历动画帧。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 调用 [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/)，传入输入路径和一个覆盖区域 (0, 0, 595, 842) 的 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)。
1. 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## 将 CDR 转换为 PDF

使用 CdrLoadOptions 加载 CorelDRAW 文件，并将生成的文档保存为 PDF。

1. 创建 [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/)。
1. 使用加载选项将 `inputFile` 加载到 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 在创建 PDF 之前，先将 EMF 转换为位图

通过 C++ 绘图库渲染 EMF，将位图编码为内存中的 PNG，然后将该流添加到 PDF 图像中。此工作流程将源文件转为位图，而非保留矢量内容。

1. 使用 System::Drawing::Image::FromFile() 加载 EMF，并构建一个位图。
1. 将位图保存为 PNG 到 MemoryStream，并将位置重置为零。
1. 创建一个 PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 和一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，使用 Image::set_ImageStream() 分配 PNG 流，并将图像添加到新页面。
1. 在图像流仍可用时，保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## 相关转换指南

- [PDF 转换](/pdf/zh/cpp/converting/)
