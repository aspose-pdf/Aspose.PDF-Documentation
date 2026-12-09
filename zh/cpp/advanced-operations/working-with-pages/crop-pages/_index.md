---
title: "在 C++ 中裁剪 PDF 页面"
linktitle: "裁剪页面"
type: docs
weight: 40
url: /zh/cpp/crop-pages/
description: "更改 PDF 页面边框，或使用 Aspose.PDF for C++ 将第一页裁剪至其首个检测到的图像放置区域。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "使用 C++ 设置 PDF 页面边框，并裁剪至图像边界"
Abstract: "了解如何使用 Aspose.PDF for C++ 将 PDF 页面边框更改为指定矩形。另一个示例将第一页裁剪至其首个检测到的图像放置区域的边界。"
---

更改 PDF 页面边框，或使用 Aspose.PDF for C++ 将第一页裁剪至其首个检测到的图像放置区域。

## 将页面边框设置为矩形

本示例保持 MediaBox 不变。页面边框更改仅影响可见区域或生产区域，不会移除框外内容。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用所提供的坐标创建一个 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/)。
1. 在第一页 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 上设置 CropBox、TrimBox、ArtBox 和 BleedBox。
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

## 裁剪至首个图像放置位置

仅裁剪至首个图像放置位置；不会为所有文本、图像或其他内容计算边界框。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 并处理第 1 页。
1. 若存在图像放置位置，则将其矩形区域赋值给首个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox。
1. 否则，打印提示未找到任何图像。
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
