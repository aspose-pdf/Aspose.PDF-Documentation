---
title: "用 C++ 创建 PDF 文档"
linktitle: "创建 PDF 文档"
type: docs
weight: 10
url: /zh/cpp/create-pdf-document/
description: "从文本创建 PDF 文档，并使用 Aspose.PDF for C++ 的 Tesseract OCR 使扫描的 PDF 文件可搜索。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中创建文本 PDF 和可搜索的扫描文档"
Abstract: "了解如何创建包含文本的 PDF 页面，使用 Aspose.PDF for C++。利用外部 Tesseract hOCR 回调函数，为扫描的 PDF 添加可搜索文本，或将页面渲染为图像，并整合 Tesseract PDF 的输出。"
---

从文本创建 PDF 文档，并使用 Aspose.PDF for C++ 的 Tesseract OCR 使扫描的 PDF 文件可搜索。

下述示例涵盖了三种工作流：创建新文档、通过 hOCR 回调添加 OCR 文本、以及从渲染后的页面重建文档。每个函数均通过 PDF 接收输出路径 `outputFile`。OCR 示例还通过 PDF 接收现有 `inputFile`。

## 创建带文本的 PDF

下述示例创建一个单页 PDF，其中包含 **Hello World!**。`outputFile` 参数指定目标 PDF 路径。新建的 `Document` 没有页面，因此在添加文本前需先添加页面。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 通过 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 添加一个页面。
1. 将包含 Hello World! 的 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 添加至页面段落中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## 创建可通过 hOCR 回调实现可搜索的 PDF

需单独安装 Tesseract 及所需语言数据。回调会调用外部 OCR 可执行程序；Aspose.PDF 会读取其生成的 hOCR 输出，并将可搜索文本添加至扫描后的 PDF 中。hOCR 包含识别出的文本及其在图像内的位置信息。

将 `tesseractExecutable` 设置为已安装的可执行文件，将 `language` 设置为已安装的语言代码，例如 `eng`。将 `tessdata` 设置为您的语言数据目录。本示例通过 `TESSDATA_PREFIX` 将该路径传递给 Tesseract。

`CreateSearchablePdf` 函数打开已扫描的 PDF，并将 `Document::CallBackGetHocr` 回调函数传递给 `Convert(callback, true)`。该回调函数将每个提供的图像写入临时位图，并等待 Tesseract 处理完成。其清理对象会在回调函数返回或发生异常时移除位图和 hOCR 文件。

1. 提供 Tesseract 可执行文件路径和已安装的 OCR 语言代码。
1. 创建一个 `Document::CallBackGetHocr` 回调，将每张图片保存为临时位图。
1. 运行 Tesseract 生成 hOCR 并检查其退出码。
1. 读取 hOCR 输出并清理临时文件。
1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 用回调调用 [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) 并检查返回结果。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## 从渲染的页面创建可搜索的 PDF

`CreateSearchablePdf2` 示例使用 Tesseract 的 PDF 输出，而非 hOCR 回调。它将每个源页面以 600 DPI 的分辨率渲染为 PNG 图像，运行 Tesseract 为该图像生成可搜索的 PDF，并按页面顺序合并生成的 PDF。输出结果基于渲染的图像重建，因此此工作流程不会保留原有的交互元素和文档结构。

在运行示例之前，请安装 Tesseract 及所需的语言数据。请根据您的安装情况更新 `tesseractExecutable`、`language` 和 `tessdata`。输出目录必须已存在且可写入。此示例在该目录中重用了 `page.png` 和 `page.pdf`；请使用一个不包含这两个文件名的专用目录，并避免重叠运行。每次成功合并后，临时文件会被删除，但如果处理失败，这些文件可能会保留。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个分辨率为 600 DPI 的 `PngDevice`。
1. 在输出目录中设置临时文件路径。
1. 为合并结果创建一个空文档。
1. 将每一页渲染到临时 PNG 文件，并关闭输出流。
1. 使用 `pdf` 输出选项运行 Tesseract 并检查其退出码。
1. 将生成的页面 PDF 合并到结果文档中。
1. 删除临时图像和页面 PDF。
1. 将合并后的可搜索 PDF 保存到 `outputFile`。

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
