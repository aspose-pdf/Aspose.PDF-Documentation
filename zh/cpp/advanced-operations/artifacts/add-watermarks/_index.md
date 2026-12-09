---
title: "在 C++ 中添加 PDF 水印对象"
linktitle: "添加水印"
type: docs
weight: 30
url: /zh/cpp/add-watermarks/
description: "使用 Aspose.PDF for C++ 在第一个 PDF 页面上添加一个样式化的文本水印对象。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中放置一个样式化文本水印对象。"
Abstract: "创建一个居中的 WatermarkArtifact，使用粗体 Arial 字体、60 度旋转和 0.2 透明度。C++ 示例将其放置在第一页面内容的后面。"
---

使用 `WatermarkArtifact` 为第 1 页添加文字水印。示例使用 Arial 字体，因此请确保该字体对应用程序可用。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 添加文字水印

创建一个居中的、粗体、72 磅 Arial 字体、BlueViolet 颜色的文字水印，旋转 60 度，透明度为 0.2。IsBackground 将其置于页面内容之后。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 配置一个 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)，设置其字体、大小、颜色和粗体样式。
1. 创建一个 [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/)，并使用 [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/) 设置其文本和状态。
1. 在 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 上设置水平和垂直对齐。
1. 在 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 上设置旋转、不透明度和 IsBackground。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将该素材添加到第一页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/WatermarkArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto state = MakeObject<Aspose::Pdf::Text::TextState>();
    state->set_FontSize(72);
    state->set_ForegroundColor(Color::get_BlueViolet());
    state->set_FontStyle(Aspose::Pdf::Text::FontStyles::Bold);
    state->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    auto artifact = MakeObject<WatermarkArtifact>();
    artifact->SetTextAndState(u"WATERMARK", state);
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    artifact->set_ArtifactVerticalAlignment(VerticalAlignment::Center);
    artifact->set_Rotation(60);
    artifact->set_Opacity(0.2);
    artifact->set_IsBackground(true);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 移动了检查和移除指南

<a id="read-watermark-text-and-bounds"></a>

有关此操作，请参见 [提取水印详情](/pdf/zh/cpp/extract-watermarks/)。

<a id="delete-watermark-artifacts"></a>

有关此操作，请参见 [移除水印](/pdf/zh/cpp/remove-watermarks/)。

## 相关工件主题

- [提取水印详情](/pdf/zh/cpp/extract-watermarks/)
- [移除水印](/pdf/zh/cpp/remove-watermarks/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
