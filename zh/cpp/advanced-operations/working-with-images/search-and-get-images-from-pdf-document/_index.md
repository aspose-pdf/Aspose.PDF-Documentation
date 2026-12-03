---
title: 在 C++ 中检查 PDF 中的图像
linktitle: 获取并搜索图像
type: docs
weight: 50
url: /zh/cpp/search-and-get-images-from-pdf-document/
description: 使用 Aspose.PDF for C++ 检查第一页 PDF 中的图像放置尺寸、坐标、分辨率、颜色类型和绘图变换。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中读取 PDF 图像几何、分辨率和颜色类型
Abstract: 了解如何使用 Aspose.PDF for C++ 检查图像放置坐标、尺寸、分辨率和颜色类型。示例还会跟踪绘图矩阵，以计算第一页上显示的图像大小和有效分辨率。
aliases:
    - "/zh/cpp/get-resolution-and-dimensions-of-embedded-images/"
    - "/zh/cpp/working-with-image-placement/"
---

使用 Aspose.PDF for C++检查第一页 PDF 的图像放置尺寸、坐标、分辨率、颜色类型和绘图变换。

## 读取图像放置参数

放置尺寸和坐标使用 PDF 点而非源图像像素。outputFile 参数未使用；结果写入控制台。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 遍历每个 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)。
1. 读取放置的 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) 宽度、高度和左下坐标。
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

## 计数图像放置的颜色类型

此计数检测到的放置次数，因此同一图像资源可能被计数多次。BlackAndWhite 和 Undefined 结果计入总数，但不计入任何类别计数器。outputFile 参数未使用。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 从每个放置的 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 中读取 [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)。
1. 计数 [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 值 Grayscale 和 Rgb。
1. 打印总放置计数以及两个类别的计数。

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

此示例检查第一页内容流中的直接图像调用。它不会递归遍历 Form XObject 或报告内联图像。outputFile 参数未使用。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 选择第 1 页并检索其 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 使用单位 [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/) 初始化堆栈。
1. 跟踪 [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) 和 [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 操作符，并应用 [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 转换。
1. 对于每个命名图像资源的 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 操作符，依据矩阵计算显示宽度和高度。
1. 跳过零尺寸结果，并将分辨率计算为像素尺寸乘以 72 再除以显示尺寸。
1. 打印资源名称、显示尺寸和有效分辨率。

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
