---
title: 在 C++ 中裁剪 PDF 页面
linktitle: 裁剪页面
type: docs
weight: 40
url: /zh/cpp/crop-pages/
description: 使用 Aspose.PDF for C++ 更改 PDF 页面框，或将首页裁剪至首次检测到的图像位置。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中设置 PDF 页面框并裁剪至图像边界
Abstract: 了解如何使用 Aspose.PDF for C++ 将 PDF 页面框更改为指定的矩形。另一个示例将首页裁剪至首次检测到的图像的边界。
---

使用 Aspose.PDF for C++ 更改 PDF 页面框，或将首页裁剪至首次检测到的图像位置。

## 将页面框设置为矩形

示例保持 MediaBox 不变。页面框的更改会影响可见或生产区域，但不会删除框外的内容。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用提供的坐标创建 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)。
1. 在第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 上设置 CropBox、TrimBox、ArtBox 和 BleedBox。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## 裁剪到第一个图像放置

这仅裁剪到第一个图像放置；它不会计算所有文本、图像或其他内容的边界框。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 并处理第 1 页。
1. 如果存在图像放置，则将其矩形分配给第一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox。
1. 否则，打印未找到图像。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
