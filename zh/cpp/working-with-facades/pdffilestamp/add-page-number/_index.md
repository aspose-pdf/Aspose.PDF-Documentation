---
title: "在 PDF 中添加页码（C++）"
linktitle: "在 PDF 中添加页码"
type: docs
weight: 30
url: /zh/cpp/page-number/
description: "在 PDF 中添加页码（C++），并使用 Aspose.PDF 中的 PdfFileStamp 外观。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "为 PDF 添加页码，采用 PdfFileStamp 门面"
Abstract: "添加页面"
---

为此任务使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。以下示例保留原始 C++ 代码和 API 参考步骤。

## 在指定坐标处添加页码

在坐标 (300, 20) 处添加页码编号。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/) 添加页码编号。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersAtCoordinates(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #", 300, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 添加页码（默认方式）

使用默认位置添加页码编号。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/) 添加页码编号。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersDefault(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #");
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 添加页码，设置位置与页边距

在 PosBottomRight 位置添加页码编号，并将所有四个边距设为 10。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/) 添加页码编号。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersWithPositionAndMargins(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddPageNumber(u"Page #", PdfFileStamp::PosBottomRight, 10, 10, 10, 10);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## 添加采用罗马数字样式的页码

设置大写罗马数字编号，起始值为 42，并在 PosUpperRight 位置添加页码。

1. 创建 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 通过 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 设置编号样式，示例值详见该占位符。
1. 通过 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) 设置起始编号，使用示例值。
1. 使用 [PdfFileStamp::AddPageNumber()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addpagenumber/) 添加页码编号。
1. 使用 [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageNumbersWithRomanStyle(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    pdfStamper->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pdfStamper->set_StartingNumber(42);
    pdfStamper->AddPageNumber(u"Page #", PdfFileStamp::PosUpperRight);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
