---
title: "在 C++ 中替换 PDF 中的图片"
linktitle: "替换图像"
type: docs
weight: 40
url: /zh/cpp/replace-image-in-existing-pdf-file/
description: "使用 Aspose.PDF for C++，在第一个 PDF 页面上替换图像资源或第一个检测到的图像位置。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中更新 PDF 图像资源和位置。"
Abstract: "学习如何使用 Aspose.PDF for C++ 将第一个图像资源或第一个检测到的图像位置替换为 PDF 页面上的内容。两个示例都会从输入 PDF 目录加载替换的 JPEG，并保存更新后的文档。"
---

使用 Aspose.PDF for C++，在第一个 PDF 页面上替换图像资源或第一个检测到的图像位置。

## 替换一个图像资源

输入必须在第 1 页的索引 1 处包含一个图像资源。替换资源可能会影响使用该资源的每个放置位置。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从输入 sample_new.jpg 目录中打开 PDF。
1. 选择第一页 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) 并调用 [Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。
1. 关闭替换图像流。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## 替换第一个检测到的图像放置位置

如果未找到放置位置，则 PDF 将不进行替换并保存。示例在检查放置位置之前会先打开替换文件。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 从输入 sample_new.jpg 目录中打开 PDF。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 如果存在放置位置，请在第一个 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 上使用 [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 调用流。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。
1. 关闭替换图像流。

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
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
