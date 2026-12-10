---
title: 在 C++ 中为 PDF 添加页脚
linktitle: 为 PDF 添加页脚
type: docs
weight: 10
url: /zh/cpp/add-footer/
description: 在 C++ 中使用 Aspose.PDF 的 PdfFileStamp 外观为 PDF 添加页脚。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileStamp 外观为 PDF 添加页脚
Abstract: 使用三个边距值均设为 20 的重载添加格式化的页脚文本。使用边距值为 20 的文件流添加图像页脚。使用边距值为 20 添加 “Sample Footer” 作为格式化文本。
---

在此任务中使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。下面的示例保留原始 C++ 代码和 API 参考步骤。

## 添加带有边距的页脚

使用三个边距值均设为 20 的重载添加格式化的页脚文本。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/) 创建文本内容和格式。
1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用 [PdfFileStamp::AddFooter()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addfooter/) 添加页脚。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddFooterWithMargins(String inputFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto text = MakeObject<FormattedText>(u"This footer has margins on all sides.");
		pdfStamper->AddFooter(text, 20, 20, 20);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_FileStamp
```

## 添加图像页脚

从文件流添加图像页脚，边距值为 20。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileStamp::AddFooter()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addfooter/) 添加页脚。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImageFooter(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    auto imageStream = System::IO::File::OpenRead(imageFile);

    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddFooter(imageStream, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 添加文本页脚

添加示例页脚作为格式化文本，边距值为 20。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).创建文本内容和格式。
1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).绑定 PDF 输入。
1. 使用 [PdfFileStamp::AddFooter()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addfooter/) 添加页脚。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddTextFooter(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto text = MakeObject<FormattedText>(u"Sample Footer");
    pdfStamper->AddFooter(text, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
