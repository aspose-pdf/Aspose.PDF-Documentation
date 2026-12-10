---
title: 在 C++ 中添加 PDF 背景
linktitle: 添加背景
type: docs
weight: 20
url: /zh/cpp/add-backgrounds/
description: 使用 Aspose.PDF for C++ 为 PDF 的第一页添加图像或纯色背景，并配置图像的不透明度。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中创建 PDF 背景工件
Abstract: 向现有 PDF 的第一页添加 BackgroundArtifact 对象。示例使用图像流，将图像不透明度设置为 0.5，或应用 DarkKhaki 背景颜色。
---

使用 `BackgroundArtifact` 在页面内容后面添加图像或纯色。所有三个示例都修改第 1 页。保持图像流活跃，直至文档保存。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写的输出路径。

## 添加背景图像

将图像作为流打开，并将其用作第一页的背景。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入的 PDF。
1. 将 imageFile 作为文件流打开。
1. 创建一个 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)。
1. 使用 [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/) 分配流。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将工件添加到第一页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>

void AddBackgroundImageToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
    imageStream->Close();
}
```

## 设置背景图片不透明度

添加图像背景，不透明度为 0.5。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 将 imageFile 作为文件流打开并创建一个 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/).。
1. 使用 [set_BackgroundImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundimage/) 设置其图像。
1. 使用 [Artifact::set_Opacity()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/set_opacity/) 将不透明度设置为 0.5。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将工件添加到第一页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>

#include <system/io/file.h>
#include <system/io/file_stream.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundImageWithOpacityToPdf(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto imageStream = System::IO::File::OpenRead(imageFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundImage(imageStream);
    artifact->set_Opacity(0.5);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 添加背景颜色

使用 PDF Color 直接创建 DarkKhaki 背景。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 创建一个 [BackgroundArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/)。
1. 通过 [set_BackgroundColor()](https://reference.aspose.com/pdf/cpp/aspose.pdf/backgroundartifact/set_backgroundcolor/) 使用 [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) 设置 DarkKhaki。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将工件添加到第一页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/BackgroundArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>

using namespace System;
using namespace Aspose::Pdf;

void AddBackgroundColorToPdf(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<BackgroundArtifact>();
    artifact->set_BackgroundColor(Color::get_DarkKhaki());
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 已移动检查和移除指南

<a id="remove-background-artifacts"></a>

有关此操作，请参阅 [移除背景](/pdf/zh/cpp/remove-backgrounds/)

## 相关工件主题

- [删除背景 ](/pdf/zh/cpp/remove-backgrounds/)
- [处理 PDF 工件 ](/pdf/zh/cpp/artifacts/)
