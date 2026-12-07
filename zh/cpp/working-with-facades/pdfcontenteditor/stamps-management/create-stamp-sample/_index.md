---
title: 在 C++ 中创建示例 Image Stamp
linktitle: 创建示例 Image Stamp
type: docs
weight: 10
url: /zh/cpp/create-stamp-sample/
description: 在 C++ 中使用 Aspose.PDF 的 PdfContentEditor 外观创建示例 Image Stamp。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfContentEditor 外观创建示例 Image Stamp
Abstract: 编写一个示例 PNG 图像，创建一个单页 PDF，并应用 ID 为 1 的 Image Stamp。
---

使用 [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) 来完成此任务。下面的示例保留了原始 C++ 代码和 API 参考步骤。

## 创建印章示例

编写一个示例 PNG 图像，创建一个单页 PDF，并应用 ID 为 1 的 Image Stamp。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按示例准备其页面。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 将印章图像与 [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) 绑定。
1. 通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 使用示例值设置印章 ID。
1. 使用示例值通过 [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 设置页码。
1. 使用 [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) 设置印章位置。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>
#include <drawing/bitmap.h>
#include <drawing/color.h>
#include <drawing/graphics.h>
#include <drawing/image.h>
#include <drawing/imaging/image_format.h>
#include <drawing/solid_brush.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void CreateStampSample(String imageFile, String outputFile)
	{
		auto image = MakeObject<System::Drawing::Bitmap>(120, 60);
		auto graphics = System::Drawing::Graphics::FromImage(image);
		graphics->Clear(System::Drawing::Color::get_White());
		graphics->FillRectangle(MakeObject<System::Drawing::SolidBrush>(System::Drawing::Color::get_Blue()), 10, 10, 100,
			40);
		image->Save(imageFile, System::Drawing::Imaging::ImageFormat::get_Png());
		auto document = MakeObject<Aspose::Pdf::Document>();
		document->get_Pages()->Add();
		auto stamper = MakeObject<Aspose::Pdf::Facades::PdfFileStamp>();
		stamper->BindPdf(document);
		auto stamp = MakeObject<Aspose::Pdf::Facades::Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_StampId(1);
		stamp->set_PageNumber(1);
		stamp->SetOrigin(100, 400);
		stamper->AddStamp(stamp);
		stamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_ContentEditor
```
