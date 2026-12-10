---
title: 在 C++ 中添加 PDF 页眉和页脚工件
linktitle: 添加页眉和页脚
type: docs
weight: 70
url: /zh/cpp/artifacts-header-footer/
description: 使用 Aspose.PDF for C++ 为第一页的 PDF 添加带样式的页眉和页脚工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中添加居中的 PDF 页眉和页脚文本
Abstract: 使用 HeaderArtifact 和 FooterArtifact 向第 1 页添加居中文本。两个示例均使用 14 磅 Arial 字体和海军蓝文本。
---

使用 `HeaderArtifact` 和 `FooterArtifact` 将运行文本添加为页面工件。每个示例仅修改第一页，并且需要系统中可用 Arial 字体。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK 并为保存 PDF 的示例使用可写的输出路径。

## 添加页眉工件

在首页添加居中文本 Sample Header。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 创建一个 [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) 并设置其文本。
1. 将其 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 配置为 Arial 字体、14 号、海军蓝文字。
1. 将 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 的水平对齐设置为居中。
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

#include <Aspose.PDF.Cpp/Artifacts/HeaderArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddHeaderArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<HeaderArtifact>();
    artifact->set_Text(u"Sample Header");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 添加页脚工件

将居中文本 Sample Footer 添加到第一页。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 创建一个 [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) 并设置其文本。
1. 将其 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 设置为 Arial，字号 14，文字颜色为海军蓝。
1. 将 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 的水平对齐方式设为居中。
1. 使用 [ArtifactCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/add/) 将该工件添加到第一页。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/FooterArtifact.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

void AddFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifact = MakeObject<FooterArtifact>();
    artifact->set_Text(u"Sample Footer");
    artifact->get_TextState()->set_FontSize(14);
    artifact->get_TextState()->set_Font(Aspose::Pdf::Text::FontRepository::FindFont(u"Arial"));
    artifact->get_TextState()->set_ForegroundColor(Color::get_Navy());
    artifact->set_ArtifactHorizontalAlignment(HorizontalAlignment::Center);
    document->get_Pages()->idx_get(1)->get_Artifacts()->Add(artifact);
    document->Save(outputFile);
}
```

## 已移动检查和拆除指南

<a id="delete-header-and-footer-artifacts"></a>

请参阅 [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/) 以执行此操作。

## 相关工件主题

- [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/)
- [处理 PDF 工件](/pdf/zh/cpp/artifacts/)
