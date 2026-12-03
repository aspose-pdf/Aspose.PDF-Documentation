---
title: 在 C++ 中向 PDF 页面添加文本和图像
linktitle: PdfFileMend 类
type: docs
weight: 90
url: /zh/cpp/pdffilemend-class/
description: 在 PDF 页面上放置图像和格式化文本，并使用 Aspose.PDF for C++ 配置合成或文字换行。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中使用 PdfFileMend 放置 PDF 文本和图像
Abstract: 使用 PdfFileMend 在明确的坐标上放置图像和格式化文本。示例包括合成设置、自动换行以及在多个页面上的文本放置。
---

使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 在 PDF 页面上放置图像和格式化文本，并配置合成或自动换行。

在 AddImage01 到 AddImage04 中，inputFile 是图像路径，函数会创建一个新的 PDF 页面。文本示例接受 PDF 路径。AddText03 在向第 1 页和第 3 页添加文本之前先追加了三页。

这些代码片段是独立的示例函数，包含各自的 SDK 包含文件和示例命名空间。配置 Aspose.PDF for C++ SDK，提供示例引用的输入资源，并选择可写的输出路径。示例保留源字段名称、页面索引、坐标和选项。

## PdfFileMend 工作流

- [将图像添加到新的 PDF](#add-an-image-to-a-new-pdf)
- [添加一张使用 Multiply 混合模式的图像 ](#add-an-image-with-multiply-blending)
- [添加图像，使用 Exclusion 混合和 Flate 过滤 ](#add-an-image-with-exclusion-blending-and-flate-filtering)
- [添加带有显式合成选项的图像 ](#add-an-image-with-explicit-compositing-options)
- [向页面添加格式化文本 ](#add-formatted-text-to-a-page)
- [设置已格式化文本的自动换行 ](#set-word-wrapping-for-formatted-text)
- [在多个页面添加文本 ](#add-text-to-multiple-pages)

<a id="add-an-image-to-a-new-pdf"></a>

## 在新 PDF 中添加图像

创建一个单页 PDF，并在矩形 (10, 650, 110, 750) 中将 inputFile 作为图像添加。

1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按所示准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) 放置图像。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage01(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    mender->AddImage(inputFile, 1, 10, 650, 110, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="add-an-image-with-multiply-blending"></a>

## 添加一张使用乘法混合的图像

在新页面上放置一张使用 Multiply 合成模式的图像。

1. 使用 [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) 配置图像混合和过滤。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按照所示准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) 放置图像。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage02(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="add-an-image-with-exclusion-blending-and-flate-filtering"></a>

## 添加使用排除混合模式和 Flate 过滤的图像

在新页面上放置一张图像，使用排除混合模式和 Flate 过滤。

1. 使用 [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) 配置图像混合和过滤。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按所示准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) 放置图像。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Exclusion, ImageFilterType::Flate);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="add-an-image-with-explicit-compositing-options"></a>

## 添加具有显式合成选项的图像

放置一张使用 Multiply 混合模式、Flate 过滤，并且将第三个合成选项设置为 false 的图像。

1. 使用 [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) 配置图像混合和过滤。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按照示例准备其页面。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) 放置图像。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage04(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply, ImageFilterType::Flate, false);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="add-formatted-text-to-a-page"></a>

## 在页面上添加格式化文本

在第 1 页的坐标 (10, 750) 添加 Welcome to Aspose!。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/) 创建文本内容和格式。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 将 PDF 输入绑定到 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)。
1. 使用 [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/) 放置格式化文本。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText01(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="set-word-wrapping-for-formatted-text"></a>

## 设置格式化文本的自动换行

在第 1 页添加格式化文本，并在保存之前将 WrapMode 设置为 ByWords。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/) 创建文本内容和格式。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 使用 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定 PDF 输入。
1. 使用 [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/) 放置格式化文本。
1. 通过 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) 使用示例值设置换行模式。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Facades/WordWrapMode.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText02(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);
    mender->set_WrapMode(WordWrapMode::ByWords);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

<a id="add-text-to-multiple-pages"></a>

## 向多个页面添加文本

将三页追加到输入 PDF，并在指定的矩形区域内向第 1 页和第 3 页添加格式化文本。

1. 使用 [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/) 创建文本内容和格式。
1. 创建 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)。
1. 创建或打开 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并按所示准备其页面。
1. 将 PDF 输入与 [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) 绑定。
1. 使用 [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/) 放置格式化文本。
1. 使用 [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`. 保存生成的 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->get_Pages()->Add();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    auto pageNums = MakeArray<int32_t>({1, 3});

    float llx = 10;
    float lly = 750;
    float urx = 310;
    float ury = 760;
    mender->AddText(message, pageNums, llx, lly, urx, ury);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```
