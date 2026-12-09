---
title: "使用 C++ 从 PDF 中提取图像"
linktitle: "从 PDF 中提取图像"
type: docs
weight: 20
url: /zh/cpp/extract-images-from-the-pdf-file/
description: "使用 Aspose.PDF for C++ 将 PDF 页面中的嵌入图像资源保存为 JPEG 格式。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中将嵌入的 PDF 图像保存为 JPEG"
Abstract: "学习如何使用 Aspose.PDF for C++ 访问第一 PDF 页面上的第一个图像资源。示例使用 JPEG 编码将该 XImage 保存到输出流中。"
---

使用 Aspose.PDF for C++ 将 PDF 页面中的嵌入图像资源保存为 JPEG 格式。

## 从第 1 页提取第一张图片

从第一页资源集合中导出一张图片。

输入必须包含第 1 页且至少有一个图片资源。示例不会遍历所有图片。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页并检索其第一个 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) 资源。
1. 打开一个可写输出流。
1. 使用 JPEG 编码保存图片。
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
