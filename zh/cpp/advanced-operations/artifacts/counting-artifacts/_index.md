---
title: 在 C++ 中计数 PDF 分页工件
linktitle: 计数工件
type: docs
weight: 40
url: /zh/cpp/counting-artifacts/
description: 使用 Aspose.PDF for C++ 在第一个 PDF 页面上计数 Watermark、Background、Header 和 Footer 分页工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中按子类型计数 PDF 分页工件
Abstract: 过滤第一页面的工件集合，仅保留分页条目，并计数四种标准子类型。该函数对缺失的子类型打印 0，且不修改或保存 PDF。
---

检查第一页面的工件集合，计数 Watermark、Background、Header 和 Footer 子类型。其他工件类型和子类型将被跳过。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写的输出路径。

## 按子类型统计分页工件

初始化四个计数器，跳过类型不是 Pagination 的工件，并为每个识别的子类型递增相应计数器。打印计数而不保存修改后的 PDF。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 遍历第一页的 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 检查 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/)，并跳过非 Pagination 工件。
1. 打开 [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 以统计水印、背景、页眉和页脚。
1. 打印这四个计数器。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>

void CountPdfArtifacts(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    int watermarks = 0, backgrounds = 0, headers = 0, footers = 0;
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() != Artifact::ArtifactType::Pagination) continue;
        switch (artifact->get_Subtype()) {
        case Artifact::ArtifactSubtype::Watermark: ++watermarks; break;
        case Artifact::ArtifactSubtype::Background: ++backgrounds; break;
        case Artifact::ArtifactSubtype::Header: ++headers; break;
        case Artifact::ArtifactSubtype::Footer: ++footers; break;
        default: break;
        }
    }
    std::cout << "Watermarks: " << watermarks << "\nBackgrounds: " << backgrounds
              << "\nHeaders: " << headers << "\nFooters: " << footers << std::endl;
}
```

## 相关工件主题

- [提取水印详情 ](/pdf/zh/cpp/extract-watermarks/)
- [删除水印 ](/pdf/zh/cpp/remove-watermarks/)
- [删除背景 ](/pdf/zh/cpp/remove-backgrounds/)
- [删除页眉和页脚 ](/pdf/zh/cpp/remove-headers-footers/)
- [处理 PDF 工件 ](/pdf/zh/cpp/artifacts/)
