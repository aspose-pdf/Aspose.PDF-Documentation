---
title: 在 C++ 中向 PDF 添加印章
linktitle: 向 PDF 添加印章
type: docs
weight: 40
url: /zh/cpp/add-stamp/
description: 在 Aspose.PDF 中使用 PdfFileStamp 外观在 C++ 中向 PDF 添加印章。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 使用 PdfFileStamp 外观向 PDF 添加印章
Abstract: 将图像绑定到印章并使用 PdfFileStamp 应用它。
---

使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 完成此任务。以下示例保留原始 C++ 代码和 API 参考步骤。

## 向 PDF 添加印章

将图像绑定到印章并使用 PdfFileStamp 应用它。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) 应用已配置的印章。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
