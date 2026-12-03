---
title: 在 C++ 中将 PDF 转换为图像
linktitle: 将 PDF 转换为图像
type: docs
weight: 40
url: /zh/cpp/convert-pdf-to-images-format/
description: 将 PDF 页面渲染为 BMP、GIF、JPEG、PNG 或多页 TIFF，并导出 SVG 文件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 C++ 将 PDF 导出为图像
Abstract: 将每个 PDF 页面渲染为 300 DPI 的编号栅格图像文件，或创建单个多页 TIFF。其他示例配置 PNG 回退字体并在不进行 ZIP 压缩的情况下导出 SVG。
aliases:
    - "/zh/cpp/convert-pdf-to-images/"
---

将 PDF 页面渲染为 BMP、GIF、JPEG、PNG 或多页 TIFF，并导出 SVG 文件。

在运行这些函数之前，请配置 Aspose.PDF for C++ SDK。传入现有的输入文件和可写的目标路径；首先创建任何必需的输出目录。每个函数都是独立的示例，其选项不会传递给其他示例。

## 将每个 PDF 页面渲染为 BMP

使用 BmpDevice 将所有页面以 300 DPI 渲染。每个文件名在 outputFile 后附加基于 1 的页码和 .bmp；请传入类似 output/page- 的前缀，而不是完整的图像文件名。

1. 打开 PDF 并获取其 Pages 集合。
1. 使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300). 创建图像设备。
1. 遍历第 1 页至最后一页，并为每个编号的输出文件创建单独的 FileStream。
1. 对当前页调用设备的 Process() 方法，然后关闭输出流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 将每个 PDF 页面渲染为 GIF

使用 GifDevice 以 300 DPI 渲染所有页面。每个文件名在 outputFile 后追加基于 1 的页码和 .gif；请传递类似 output/page- 的前缀，而不是完整的图像文件名。

1. 打开 PDF 并获取其 Pages 集合。
1. 使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300). 创建图像设备。
1. 从第 1 页遍历至页面总数，并为每个编号的输出文件创建单独的 FileStream。
1. 为当前页面调用设备的 Process() 方法，然后关闭输出流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 将每个 PDF 页面渲染为 JPEG

使用 JpegDevice 将所有页面以 300 DPI 渲染。每个文件名在 outputFile 后加上从 1 开始的页码和 .jpeg；请传入类似 output/page- 的前缀，而不是完整的图像文件名。

1. 打开 PDF 并获取其 Pages 集合。
1. 使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300). 创建图像设备。
1. 从第 1 页遍历到页数上限，并为每个编号的输出文件创建单独的 FileStream。
1. 对当前页调用设备的 Process() 方法，然后关闭输出流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 将每个 PDF 页面呈现为 PNG

使用 PngDevice 以 300 DPI 渲染所有页面。每个文件名在 outputFile 后附加从 1 开始的页码和 .png；传入类似 output/page- 的前缀，而不是完整的图像文件名。

1. 打开 PDF 并获取其 Pages 集合。
1. 使用 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300). 创建图像设备。
1. 从第 1 页遍历到页面总数，并为每个编号的输出文件创建单独的 FileStream。
1. 调用设备的 Process() 方法处理当前页面，然后关闭输出流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 使用回退字体渲染 PNG

在将 RenderingOptions::DefaultFontName 设置为 Arial 之后，以 300 DPI 渲染每一页。确保 Arial 可用。输出文件名在 outputFile 后追加页码和 .png。

1. 打开 PDF 并创建一个 [PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/)，其中包含 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)。
1. 创建 [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/),，将 DefaultFontName 设置为 Arial，并将选项分配给设备。
1. 遍历所有页面，将每页处理为带编号的 PNG 流，然后关闭该流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 将 PDF 导出为 SVG

禁用 CompressOutputToZipArchive 并将 TreatTargetFileNameAsDirectory 设置为 true。将目标目录作为 outputFile 传递；此示例将写入 SVG 输出而不是 ZIP 存档。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建 [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/)。
1. 在 [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/) 中将 `CompressOutputToZipArchive` 设置为 `false`。
1. 在 [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/) 中将 `TreatTargetFileNameAsDirectory` 设置为 `true`。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果，传递输出路径和选项。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## 将所有页面渲染为一个 TIFF

将第 1 页至文档总页数的页面渲染为单个 TIFF，分辨率为 300 DPI。使用 LZW 压缩，默认颜色深度，并将 SkipBlankPages=false 以保留空白页。

1. 打开 PDF 并创建 [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/)。
1. 将 Compression 设置为 LZW，Depth 设置为 Default，SkipBlankPages 设置为 false。
1. 创建一个 [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/)，包含 [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) 和这些设置。
1. 将文档从第 1 页处理至页数结束，写入同一输出流，然后关闭它。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## 相关转换指南

- [PDF 转换 ](/pdf/zh/cpp/converting/)
