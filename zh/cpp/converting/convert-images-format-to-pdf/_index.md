---
title: "使用 C++ 将图像格式转换为 PDF"
linktitle: "将图像转换为 PDF"
type: docs
weight: 60
url: /zh/cpp/convert-images-format-to-pdf/
description: "使用 Aspose.PDF，在 C++ 中将 BMP、JPEG、PNG、EMF、DICOM、TIFF、CGM 和 SVG 图像转换为 PDF。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 从光栅和矢量图像创建 PDF 文件"
Abstract: "学习如何使用 Aspose.PDF for C++ 将 BMP、JPEG、PNG、EMF、DICOM、TIFF、CGM 和 SVG 图像转换为 PDF。示例中使用图像放置或格式特定的加载选项，并演示了从 JPEG 和 SVG 页面大小调整中获取页面大小。"
---

将图像文件转换为 PDF 文档，使用 Aspose.PDF for C++。这些示例将图像放置在 PDF 页面上，或加载具有专用选项的矢量格式。它们还涵盖 SVG 页面大小调整和从 JPEG 位图导出的页面尺寸。

## 将 BMP 转换为 PDF

在新创建的 PDF 文档的页面上放置 BMP 图像。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，并将它的 File 属性设置为输入图像路径。
1. 将图像添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 JPEG 转换为 PDF

在新的 PDF 文档中将 JPEG 图像放置在页面上。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，并将它的 File 属性设置为输入图像路径。
1. 将图像添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 从 JPEG 设置 PDF 页面尺寸

使用位图获取 JPEG 尺寸，并配置 PDF 页面大小和边距。

源文件添加了相同的图像对象两次；它被保留下来，而不是静默修正。如果您需要单个图像放置，请检查输出结果。位图像素尺寸直接分配给 PDF 页面尺寸；示例未根据图像 DPI 计算页面大小。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 打开图像文件并创建一个 System::Drawing::Bitmap。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) 并将其添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 根据位图尺寸设置 [PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/) 的高度和宽度。
1. 将所有页面边距设置为零。
1. 再次将图像添加到段落集合中，如所提供的源文件所示。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 PNG 转换为 PDF

将 PNG 图像放置于新建 PDF 文档的页面上。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，并将它的 File 属性设置为输入图像路径。
1. 将图像添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 EMF 转换为 PDF

将 EMF 图像放置于新建 PDF 文档的页面上。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)，并将它的 File 属性设置为输入图像路径。
1. 将图像添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 DICOM 转换为 PDF {#convert-dicom-to-pdf}

将 DICOM 图像放置于新建 PDF 文档的页面上。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) 并将其 File 属性设置为 DICOM 路径。
1. 将 FileType 设置为 ImageFileType::Dicom。
1. 将图像添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 通过流将 TIFF 转换为 PDF

加载 TIFF 位图，并通过内存流将其图像数据传递给 PDF 图像。

本示例创建一个 PDF 页面，不遍历 TIFF 帧。它并非一个多页 TIFF 的每一帧导出示例。

1. 创建一个空的 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) 的页面。
1. 将输入 TIFF 作为可读流打开，并构造 System::Drawing::Bitmap。
1. 创建一个 [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) 和一个 System::IO::MemoryStream。
1. 使用 TIFF 编码将位图保存到内存流。
1. 设置图像的 ImageStream，并将其添加到页面的 [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) 集合。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 CGM 转换为 PDF

使用格式特定选项加载 CGM 源文件并保存为 PDF。

1. 创建 [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/)。
1. 使用输入文件路径和加载选项构造一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 将 SVG 转换为 PDF {#convert-svg-to-pdf}

使用格式特定选项加载 SVG 源文件并保存为 PDF。

1. 创建 [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/)。
1. 使用输入文件路径和加载选项构造一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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

## 使用页面大小调整转换 SVG

启用自动页面大小调整，并选择由示例提供的 SVG 转换引擎。

1. 创建 [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/)。
1. 将 AdjustPageSize 设置为 true。
1. 将 ConversionEngine 设置为 SvgLoadOptions::ConversionEngines::NewEngine。
1. 从 SVG 路径和选项构建 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出文件。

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
