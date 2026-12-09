---
title: "在 C++ 中向 PDF 添加图像"
linktitle: "添加图像"
type: docs
weight: 10
url: /zh/cpp/add-image-to-existing-pdf-file/
description: "使用页面矩形、绘图运算符、Flate 压缩或替代文本并通过 Aspose.PDF for C++ 创建包含图像的 PDF 文档；"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 将图像插入新创建的 PDF 页"
Abstract: "了解如何创建包含图像的 PDF 页，并借助 Aspose.PDF for C++ 进行实现。示例中使用了页面矩形、绘图运算符、Flate 压缩以及尝试分配替代文本的方法；"
---

使用页面矩形、绘图运算符、Flate 压缩或替代文本并通过 Aspose.PDF for C++ 创建包含图像的 PDF 文档；

## 向新页面添加图像

在这四个示例中，inputFile 为图像文件，输出为新创建的 PDF。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个页面。
1. 定义一个坐标为(20, 730, 120, 830)的 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)。
1. 在 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 上调用 [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)，传入输入图像路径及矩形区域。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## 使用 PDF 操作符绘制图像

该矩阵将图像缩放到页面宽度，并垂直居中。高图像可能超出页面边界。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并打开输入图像流。
1. 添加一页并将页面大小设置为 842 乘 595 点。
1. 将流添加到 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) 并保留返回的资源名称。
1. 根据 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 像素宽高比计算页面宽度对应的图像高度。
1. 向页面内容中添加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/)、[ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)、[Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 操作符。
1. 关闭图像流。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## 添加使用 Flate 压缩的图像

固定的方形矩阵可以改变非方形图像的显示宽高比。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)，打开图像流，并添加页面。
1. 使用 [ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) 设置为 Flate 将图像添加到 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 添加 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 和一个 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/)，将图像缩放为 600x600 点。
1. 使用 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 绘制指定资源，并使用 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 恢复图形状态。
1. 关闭图像流。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## 为图像添加替代文本

示例尝试设置替代文本并报告是否成功。它不验证 PDF/UA 的合规性。请使用提供 TrySetAlternativeText() 方法的 SDK 版本。

1. 创建一个 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并添加一个尺寸为 842x595 点的页面。
1. 使用覆盖页面的矩形调用 [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 方法于 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 选择第一个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 资源，并使用描述和页面调用 [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)。
1. 打印返回的成功标志。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
