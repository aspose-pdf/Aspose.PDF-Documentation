---
title: 在 C++ 中提取 PDF 图像
linktitle: 提取图像
type: docs
weight: 30
url: /zh/cpp/extract-images-from-pdf-file/
description: 使用 Aspose.PDF for C++ 保存嵌入的 PDF 图像，提取位于特定区域的图像，并读取图像的替代文本。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中导出 PDF 图像并读取替代文本
Abstract: 了解如何使用 Aspose.PDF for C++ 保存嵌入的 PDF 图像并按页面区域筛选图像位置。另一个示例读取替代文本，并为每个检测到的位置打印返回的第一项。
---

使用 Aspose.PDF for C++ 保存嵌入的 PDF 图像，提取位于区域的图像，并读取图像的替代文本。

## 保存第一张图像

输入必须在第 1 页至少包含一个图像资源。此操作导出嵌入的图像，而非渲染的页面。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建输出文件流。
1. 在第 1 页选择第一个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 资源。
1. 对图像调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 并使用输出流。
1. 关闭流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## 提取放置在区域内的图像

例如，image_index.jpg 变为 image_1.jpg、image_2.jpg，依此类推。该函数按矩形过滤放置项并导出完整的嵌入图像；它不会将图像像素裁剪到该区域。

1. 要求输出文件名包含文字索引。
1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问页面 1。
1. 创建区域 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)，从 (0, 0) 到 (590, 590)。
1. 检查左下角和右上角两个放置点是否都位于该区域内。
1. 对于每个匹配的 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/),，将其 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 保存到编号的输出流中。
1. 关闭每个输出流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## 读取图像替代文本

outputFile 参数未使用：此函数写入控制台。它仅打印每个放置项返回的第一个替代文本项。请使用支持 GetAlternativeText() 的 SDK 版本。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 遍历检测到的 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 对象。
1. 在每个带有页面的 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 上调用 [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)。
1. 打印第一个返回的项目，如果没有返回则为空字符串。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
