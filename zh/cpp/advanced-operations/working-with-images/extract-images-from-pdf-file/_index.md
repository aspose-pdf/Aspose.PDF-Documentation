---
title: "使用 C++ 从 PDF 中提取图像"
linktitle: "提取图像"
type: docs
weight: 30
url: /zh/cpp/extract-images-from-pdf-file/
description: "保存内嵌的 PDF 图像，提取位于特定区域内的图像，并使用 Aspose.PDF for C++ 读取图像的替代文本。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "导出 PDF 图像并读取替代文本（C++）"
Abstract: "学习如何保存嵌入的 PDF 图像，并通过 Aspose.PDF for C++ 按页面区域过滤图像位置。另一个示例读取替代文本，并为每个检测到的位置打印第一个返回的项。"
---

保存内嵌的 PDF 图像，提取位于特定区域内的图像，并使用 Aspose.PDF for C++ 读取图像的替代文本。

## 保存第一个图像

输入必须包含至少一个位于第 1 页的图像资源。此操作导出嵌入式图像，而非渲染页面。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建输出文件流。
1. 选择第 1 页上的第一个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 资源。
1. 在图像上调用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)，并输出流。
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

例如，image_index.jpg 变成 image_1.jpg，image_2.jpg，依此类推。该函数根据其矩形过滤放置项，并导出完整的嵌入图像；它不会裁剪图像像素到区域。

1. 要求输出文件名包含字面文本索引。
1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 从 (0, 0) 到 (590, 590) 创建一个区域 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)。
1. 检查左下角和右上角放置的角落是否都在区域内。
1. 对于每个匹配的 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)，将其 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 保存到编号的输出流中。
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

outputFile 参数未使用：此函数将输出写入控制台。它仅打印每个放置位置返回的第一个替代文本项。请使用暴露 GetAlternativeText() 的 SDK 版本。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 遍历检测到的 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 对象。
1. 对每个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 调用 [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)，并传入页面。
1. 打印返回的第一个项目，如果没有返回则打印空字符串。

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
