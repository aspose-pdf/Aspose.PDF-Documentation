---
title: 在 C++ 中添加 PDF 水印工件
linktitle: 添加水印
type: docs
weight: 30
url: /zh/cpp/add-watermarks/
description: 使用 Aspose.PDF for C++ 在 PDF 的第一页添加带样式的文本水印工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中放置带样式的文本水印工件
Abstract: 创建一个居中的 WatermarkArtifact，使用粗体 Arial 文本，旋转 60 度，不透明度为 0.2。C++ 示例将其置于第一页内容之后。
---

使用 `WatermarkArtifact` 将文本水印添加到第 1 页。示例使用 Arial 字体，请确保该字体对应用程序可用。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并在保存 PDF 的示例中使用可写的输出路径。

## 添加文本水印

创建一个居中的 WATERMARK，使用加粗的 72 磅 Arial 字体，颜色为 BlueViolet，旋转 60 度，不透明度为 0.2。IsBackground 将其置于页面内容之后。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入的 PDF。
1. 使用 Arial、大小、颜色和加粗样式配置 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)。
1. 创建一个 [WatermarkArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/watermarkartifact/)，并使用 [Artifact::SetTextAndState()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/settextandstate/) 设置其文本和状态。
1. 在 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 上设置水平和垂直对齐。
1. 在 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 上设置旋转、不透明度和 IsBackground。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将 artifact 添加到第一页。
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

## 已移动检查和删除指南

<a id="read-watermark-text-and-bounds"></a>

请参阅 [提取水印详情](/pdf/zh/cpp/extract-watermarks/) 以进行此操作。

<a id="delete-watermark-artifacts"></a>

请参阅 [删除水印](/pdf/zh/cpp/remove-watermarks/) 以进行此操作。

## 相关工件主题

- [提取水印详情](/pdf/zh/cpp/extract-watermarks/)
- [删除水印](/pdf/zh/cpp/remove-watermarks/)
- [处理 PDF 工件](/pdf/zh/cpp/artifacts/)
