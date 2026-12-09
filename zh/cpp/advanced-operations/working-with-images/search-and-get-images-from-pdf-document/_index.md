---
title: "使用 C++ 检查 PDF 中的图像"
linktitle: "获取与搜索图像"
type: docs
weight: 50
url: /zh/cpp/search-and-get-images-from-pdf-document/
description: "使用 Aspose.PDF for C++ 检查第一个 PDF 页面上的图像放置位置的尺寸、坐标、分辨率、颜色类型和绘图变换。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 读取 PDF 图像的几何、分辨率和颜色类型"
Abstract: "学习如何检查图像放置坐标、尺寸、分辨率和颜色类型，参见 Aspose.PDF for C++。示例还跟踪绘图矩阵，以计算第一页上显示的图像大小和有效分辨率。"
---

使用 Aspose.PDF for C++ 检查第一个 PDF 页面上的图像放置位置的尺寸、坐标、分辨率、颜色类型和绘图变换。

## 读取图像放置参数

放置尺寸和坐标以 PDF 点为单位，而非源图像像素。outputFile 参数未使用；结果将写入控制台。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 遍历每个 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)。
1. 读取放置 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 的宽度、高度和左下角坐标。
1. 读取水平和垂直分辨率并打印结果。

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## 统计图像放置的颜色类型

此计数检测到的放置次数，因此一个图像资源可能被多次计数。黑白和未定义结果包含在总数中，但不包含在任一类别计数中。outputFile 参数未使用。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 从每个放置 [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 读取 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)。
1. 统计 [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 值灰度和 Rgb。
1. 打印放置总数和两个类别的计数。

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## 检查绘图矩阵和有效分辨率

本示例检查第一页内容流中的直接图像调用。它不会递归遍历表单 XObject 或报告内嵌图像。outputFile 参数未使用。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页并检索其 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 用单位矩阵初始化一个堆栈 [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/)。
1. 跟踪 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 操作符，并应用 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 变换。
1. 对每个命名图像资源的 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 操作符，从矩阵计算显示的宽度和高度。
1. 跳过零大小的结果，并将分辨率计算为像素大小乘以 72 再除以显示大小。
1. 打印资源名称、显示大小和有效分辨率。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
