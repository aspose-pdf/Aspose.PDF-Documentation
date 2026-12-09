---
title: "使用 C++ 渲染 PDF 并合并图像"
linktitle: "PdfConverter 类"
type: docs
weight: 70
url: /zh/cpp/pdfconverter-class/
description: "使用 PDF 渲染页面为 JPEG 图像，并将输入图像合并为 JPEG、TIFF 或 PDF 输出，使用 Aspose.PDF for C++。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 渲染 PDF 页面并合并图像"
Abstract: "使用 PdfConverter 渲染 PDF 页面，配置分辨率和页面选择，并在转换期间替换字体。图像示例创建水平、垂直和居中的组合、多页 TIFF，以及包含合并图像的 PDF。"
---

使用 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) 将 PDF 页面渲染为 JPEG 图像，并将输入图像合并为 JPEG、TIFF 或 PDF 输出。

转换函数将编号的 JPEG 文件写入 outputFolder。图像合并函数会排序 inputDirectory 中匹配 MergeImages*.jpg 的文件，若不存在则失败。TIFF 变体使用 Document 和 TiffDevice 而非 MergeImagesAsTiff，以匹配提供的兼容性解决方案。

这些代码片段是独立的示例函数，包含其 SDK 和示例命名空间。配置 Aspose.PDF for C++ SDK，提供示例所引用的输入资源，并选择可写输出路径。示例保留源字段名称、页面索引、坐标和选项。

## PdfConverter 工作流

- [渲染 PDF 页面为 JPEG 图像](#render-pdf-pages-as-jpeg-images)
- [使用分辨率和 CropBox 设置渲染页面](#render-pages-with-resolution-and-cropbox-settings)
- [使用字体替换进行转换](#convert-with-font-substitution)
- [垂直合并图像](#merge-images-vertically)
- [水平合并图像](#merge-images-horizontally)
- [使用居中模式合并图像](#merge-images-with-center-mode)
- [从图像创建多页 TIFF](#create-a-multipage-tiff-from-images)
- [将合并后的图像放置到 PDF 中](#place-merged-images-in-a-pdf)

## 将 PDF 页面渲染为 JPEG 图像 {#render-pdf-pages-as-jpeg-images}

渲染 PDF 并将每页图像写入编号的 JPEG 文件。

1. 创建 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/) 准备页面渲染。
1. 检查另一个带有 [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/) 的图像。
1. 使用 [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/) 写入每个图像。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
	using namespace System;
	using namespace Aspose::Pdf;
	using Aspose::Pdf::Facades::PdfConverter;

	void ConvertPdfPagesToImages01(String inputFile, String outputFolder)
	{
		auto converter = MakeObject<PdfConverter>();
		converter->BindPdf(inputFile);

		converter->DoConvert();
		System::IO::Directory::CreateDirectory_(outputFolder);
		int imageNumber = 1;
		while (converter->HasNextImage())
		{
			String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
			converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
			++imageNumber;
		}
	}
} // namespace Facades::Examples::PDF_Converter
```

## 使用分辨率和 CropBox 设置渲染页面 {#render-pages-with-resolution-and-cropbox-settings}

使用裁剪框坐标和生产形式呈现，从第 2 页以 600 DPI 渲染。

1. 创建 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用示例值通过 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) 设置坐标类型。
1. 使用示例值通过 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) 设置分辨率。
1. 通过 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) 使用示例值设置文档呈现模式。
1. 通过 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/) 使用示例值设置起始页。
1. 使用 [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/) 准备页面渲染。
1. 检查另一个带有 [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/) 的图像。
1. 使用 [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/) 写入每个图像。

```cpp
#include <Aspose.PDF.Cpp/Devices/FormPresentationMode.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/PageCoordinateType.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertPdfPagesToImages02(String inputFile, String outputFolder)
{
    auto converter = MakeObject<PdfConverter>();
    converter->BindPdf(inputFile);
    converter->set_CoordinateType(PageCoordinateType::CropBox);
    converter->set_Resolution(MakeObject<Devices::Resolution>(600));
    converter->set_FormPresentationMode(Devices::FormPresentationMode::Production);
    converter->set_StartPage(2);
    converter->DoConvert();
    System::IO::Directory::CreateDirectory_(outputFolder);
    int imageNumber = 1;
    while (converter->HasNextImage())
    {
        String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
        converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
        ++imageNumber;
    }
}
} // namespace Facades::Examples::PDF_Converter
```

## 使用字体替换进行转换 {#convert-with-font-substitution}

在渲染期间暂时将 Helvetica 替换为 Arial。转换完成后及异常路径中移除该替换。

1. 创建 [PdfConverter](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfConverter::DoConvert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/doconvert/) 准备页面渲染。
1. 检查另一个带有 [PdfConverter::HasNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/hasnextimage/) 的图像。
1. 使用 [PdfConverter::GetNextImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/getnextimage/) 写入每个图像。

```cpp
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/FontSubstitutionCollection.h>
#include <Aspose.PDF.Cpp/CommonData/Text/Fonts/FontSubstitutions/SimpleFontSubstitution.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <drawing/imaging/image_format.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void ConvertWithFontSubstitution(String inputFile, String outputFolder)
{
    auto substitutions = Aspose::Pdf::Text::FontRepository::get_Substitutions();
    auto substitution = MakeObject<Aspose::Pdf::Text::SimpleFontSubstitution>(u"Helvetica", u"Arial");
    substitutions->Add(substitution);
    try
    {
        auto converter = MakeObject<PdfConverter>();
        converter->BindPdf(inputFile);

        converter->DoConvert();
        System::IO::Directory::CreateDirectory_(outputFolder);
        int imageNumber = 1;
        while (converter->HasNextImage())
        {
            String outputFile = outputFolder + u"/" + String::Format(u"{0}_out.jpg", imageNumber);
            converter->GetNextImage(outputFile, System::Drawing::Imaging::ImageFormat::get_Jpeg());
            ++imageNumber;
        }
    }
    catch (...)
    {
        substitutions->Remove(substitution);
        throw;
    }
    substitutions->Remove(substitution);
}
} // namespace Facades::Examples::PDF_Converter
```

## 垂直合并图像 {#merge-images-vertically}

对匹配的 JPEG 输入进行排序，并垂直组合成一个 JPEG 输出。

1. 使用 [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/) 将准备好的图像流进行合并。

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages01(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## 水平合并图像 {#merge-images-horizontally}

对匹配的 JPEG 输入进行排序，并水平组合成一个 JPEG 输出。

1. 使用 [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/) 将准备好的图像流进行合并。

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages02(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Horizontal, 1, 1);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## 使用居中模式合并图像 {#merge-images-with-center-mode}

使用 Center 模式和提供的 2x2 间距参数合并匹配的 JPEG 输入。

1. 使用 [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/) 将准备好的图像流进行合并。

```cpp
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages03(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Center, 2, 2);
    auto output = System::IO::File::Create(outputFile);
    mergedImage->CopyTo(output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## 从图像创建多页 TIFF {#create-a-multipage-tiff-from-images}

为每个输入图像创建一个 PDF 页面，并将临时文档渲染为 72 DPI 的 24 位多页 TIFF 文件。

1. 收集并排序匹配的输入图像。
1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，并添加一个包含每个输入图像的页面。
1. 为 24 位输出和 72 DPI 分辨率配置 [TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/)。
1. 使用 [TiffDevice::Process()](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/process/) 写入多页 TIFF 文件，并关闭输出流。

```cpp
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <drawing/bitmap.h>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages04(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    // C++ 26.9 cannot use MergeImagesAsTiff because its drawing runtime
    // lacks frame enumeration. Render one image per TIFF frame instead.
    auto document = MakeObject<Document>();
    for (auto stream : streams)
    {
        auto bitmap = MakeObject<System::Drawing::Bitmap>(stream);
        int width = bitmap->get_Width();
        int height = bitmap->get_Height();
        stream->set_Position(0);
        auto page = document->get_Pages()->Add();
        page->SetPageSize(width, height);
        page->AddImage(stream, MakeObject<Rectangle>(0, 0, width, height));
    }
    auto settings = MakeObject<Devices::TiffSettings>();
    settings->set_Depth(Devices::ColorDepth::Format24bpp);
    auto device = MakeObject<Devices::TiffDevice>(MakeObject<Devices::Resolution>(72), settings);
    auto output = System::IO::File::Create(outputFile);
    device->Process(document, 1, document->get_Pages()->get_Count(), output);
    output->Close();
}
} // namespace Facades::Examples::PDF_Converter
```

## 将合并的图像放置在 PDF {#place-merged-images-in-a-pdf}

垂直合并输入图像，将合并后的图像放置在新的 PDF 页面上，并保存 PDF。

1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按所示准备其页面。
1. 使用 [PdfConverter::MergeImages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfconverter/mergeimages/) 将准备好的图像流进行合并。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/ImageMergeMode.h>
#include <Aspose.PDF.Cpp/Facades/PdfConverter.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <algorithm>
#include <stdexcept>
#include <system/collections/list.h>
#include <system/io/directory.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/memory_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Converter
{
using namespace System;
using namespace Aspose::Pdf;
using Aspose::Pdf::Facades::PdfConverter;

void MergeImages05(String inputDirectory, String outputFile)
{
    auto imageFiles = System::IO::Directory::GetFiles(inputDirectory, u"MergeImages*.jpg");
    std::sort(imageFiles->begin(), imageFiles->end());
    if (imageFiles->get_Length() == 0)
    {
        throw std::runtime_error("No images matching MergeImages*.jpg");
    }
    auto streams = MakeObject<System::Collections::Generic::List<SharedPtr<System::IO::Stream>>>();
    for (const auto &imageFile : imageFiles)
    {
        auto bytes = System::IO::File::ReadAllBytes(imageFile);
        streams->Add(MakeObject<System::IO::MemoryStream>(bytes));
    }
    auto mergedImage = PdfConverter::MergeImages(streams, Aspose::Pdf::Drawing::ImageFormat::Jpeg,
                                                 Aspose::Pdf::Facades::ImageMergeMode::Vertical, 1, 1);
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(mergedImage, MakeObject<Rectangle>(10, 120, 400, 720));
    document->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Converter
```
