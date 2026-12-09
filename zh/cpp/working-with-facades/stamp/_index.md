---
title: "在 C++ 中配置 PDF 图像和文本水印"
linktitle: "印章类"
type: docs
weight: 150
url: /zh/cpp/stamp-class/
description: "使用 Aspose.PDF for C++ 创建图像、PDF-页及文本印章，并支持位置、旋转、透明度和页面选择功能。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中配置与应用 PDF 印章对象"
Abstract: "使用 Stamp facade 与 PdfFileStamp 应用图像、PDF 页面和格式化文本。示例中配置了原点、大小、旋转角度、背景放置方式、不透明度以及目标页面。"
---

使用 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 创建图像、PDF-页及文本印章，并支持位置、旋转、透明度和页面选择功能。

上述示例使用 Aspose::Pdf::Facades::Stamp。请提供所需的图像或印章 PDF 文件；PDF-页示例使用印章源文件的第 1 页。

这些代码片段是独立的示例函数，包含其 SDK 和示例命名空间。配置 Aspose.PDF for C++ SDK，提供示例所引用的输入资源，并选择可写输出路径。示例保留源字段名称、页面索引、坐标和选项。

## 印章工作流

- [添加背景图片水印](#add-background-image-stamp)
- [添加图片水印](#add-image-stamp)
- [添加 PDF 页面作为水印](#add-pdf-page-as-stamp)
- [在 PDF 上添加旋转水印](#add-rotating-stamp-to-pdf)
- [在指定页面添加水印](#add-stamp-to-specific-pages)
- [添加带有文本状态的文本印章](#add-text-stamp-with-text-state)

## 添加背景图片水印 {#add-background-image-stamp}

在页面内容后方应用图像印章，不透明度为 0.35，旋转 45 度，尺寸为 160×80，原点位置为(200, 300)。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 和 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将印章图像与 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) 绑定。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置背景属性，并使用示例值。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置不透明度，并使用示例值。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置质量，并使用示例值。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置旋转（使用示例值）。
1. 通过 [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) 设置图像印章的尺寸。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## 添加图片水印 {#add-image-stamp}

在位置 (36, 520) 应用 ID 为 1 的图片印章。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 和 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将印章图像与 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) 绑定。
1. 使用示例值通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置印章 ID。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## 将 PDF 页作为印章添加 {#add-pdf-page-as-stamp}

使用 stampPdf 中的第 1 页作为印章，应用至目标 PDF 的第 1 页，位置为 (36, 250)。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 和 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将源 PDF 页与 [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/) 进行装订。
1. 使用示例值通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置页码。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## 向 PDF 添加旋转印章 {#add-rotating-stamp-to-pdf}

在第 1 页上放置一个 100×100 的图像印章，位置为页面宽度和高度的一半，并将其旋转 90 度。

1. 创建 [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)、[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 和 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将印章图像与 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) 绑定。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置背景属性，并使用示例值。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置页面，使用示例值。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置旋转（使用示例值）。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 使用 [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/) 读取页面宽度。
1. 使用 [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/) 读取页面高度。
1. 通过 [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) 设置图像印章的尺寸。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## 在指定页面添加水印 {#add-stamp-to-specific-pages}

将图像印章限制在第 1 页，尺寸为 120×60，原点坐标为(400, 40)。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 和 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将印章图像与 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) 绑定。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置页面，使用示例值。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 通过 [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) 设置图像印章的尺寸。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## 添加带有文本状态的文本印章 {#add-text-stamp-with-text-state}

将格式化后的审批文本和 TextState 绑定到印章上，并以 15 度旋转应用在坐标(36, 700)处。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/) 创建文本内容和格式。
1. 通过 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 配置文本外观。
1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 和 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 将格式化后的印章文本与 [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/) 绑定。
1. 使用 [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/) 设置印章文本样式。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置旋转（使用示例值）。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
