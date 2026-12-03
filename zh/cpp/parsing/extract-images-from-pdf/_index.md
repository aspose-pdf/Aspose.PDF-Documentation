---
title: 在 C++ 中从 PDF 提取图像
linktitle: 从 PDF 中提取图像
type: docs
weight: 20
url: /zh/cpp/extract-images-from-the-pdf-file/
description: 使用 Aspose.PDF for C++ 将 PDF 页面中的嵌入式图像资源另存为 JPEG。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将嵌入式 PDF 图像保存为 JPEG
Abstract: 了解如何使用 Aspose.PDF for C++ 访问 PDF 第一页上的第一个图像资源。该示例使用 JPEG 编码将该 XImage 保存到输出流中。
---

使用 Aspose.PDF for C++ 将 PDF 页面中的嵌入式图像资源另存为 JPEG。

## 从第 1 页提取第一张图像

从第一页资源集合中导出一张图像。

输入必须包含第 1 页且至少有一个图像资源。示例不会遍历所有图像。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页并检索其第一个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 资源。
1. 打开可写的输出流。
1. 使用 JPEG 编码保存图像。
1. 关闭流。

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
