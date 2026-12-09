---
title: "在 C++ 中添加 PDF 标题和页脚图形"
linktitle: "添加页眉和页脚"
type: docs
weight: 70
url: /zh/cpp/artifacts-header-footer/
description: "使用 Aspose.PDF for C++，为第一个 PDF 页面添加样式化的标题和页脚图形。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中添加居中的 PDF 标题和页脚文本。"
Abstract: "使用 HeaderArtifact 和 FooterArtifact 为第一页添加居中文本。两个示例均使用 14 号 Arial 字体和深蓝色文字。"
---

使用 `HeaderArtifact` 和 `FooterArtifact` 添加页眉页脚运行文本。每个示例仅修改第一页，且需要 Arial 字体可用。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 添加一个标题构件

在第一页添加居中的文本 Sample Header。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [HeaderArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerartifact/) 并设置其文本。
1. 将其 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 配置为 Arial 字体，字号 14，深蓝色文字。
1. 将 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 的水平对齐方式设置为居中。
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

## 添加页脚构件

在第一页添加居中的文本“Sample Footer”

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个 [FooterArtifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/footerartifact/) 并设置其文本。
1. 将其 [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) 配置为 Arial 字体，字号 14，深蓝色文字。
1. 将 [Artifact](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/) 的水平对齐方式设置为居中。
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

## 移动了检查和移除指南

<a id="delete-header-and-footer-artifacts"></a>

有关此操作，请参见 [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/)。

## 相关工件主题

- [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
