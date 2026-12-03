---
title: 在 C++ 中替换 PDF 中的图像
linktitle: 替换图像
type: docs
weight: 40
url: /zh/cpp/replace-image-in-existing-pdf-file/
description: 使用 Aspose.PDF for C++ 替换图像资源或第一 PDF 页上检测到的第一个图像放置位置。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中更新 PDF 图像资源和放置位置
Abstract: 了解如何使用 Aspose.PDF for C++ 替换 PDF 页面上的第一个图像资源或检测到的第一个图像放置位置。两个示例都从输入 PDF 目录加载替换的 JPEG，并保存更新后的文档。
---

使用 Aspose.PDF for C++替换第一个 PDF 页面上的图像资源或检测到的第一个图像放置位置。

## 替换图像资源

输入必须在第 1 页的索引 1 处包含图像资源。替换资源可能会影响使用该资源的所有放置位置。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 从输入 PDF 目录打开 sample_new.jpg。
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

## 替换检测到的第一个图像位置

如果未找到位置，PDF 将在不进行替换的情况下保存。示例在检查位置之前打开替换文件。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 从输入 PDF 目录打开 sample_new.jpg。
1. 使用 [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) 访问第 1 页。
1. 如果存在位置，请在具有该流的第一个 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) 上调用 [Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)。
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
