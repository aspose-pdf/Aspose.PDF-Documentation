---
title: "在 C++ 中统计 PDF 分页构件"
linktitle: "统计构件"
type: docs
weight: 40
url: /zh/cpp/counting-artifacts/
description: "使用 Aspose.PDF for C++ 在第 PDF 页上统计水印、背景、页眉和页脚分页构件的数量。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中按子类型统计 PDF 分页构件"
Abstract: "将第一页构件集合过滤为分页条目，并统计四种标准子类型。该函数对缺失的子类型打印零，且不修改或保存 PDF。"
---

检查第一页的 artifact 集合，并统计 Watermark、Background、Header 和 Footer 子类型。其他 artifact 类型和子类型被跳过。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 按子类型统计分页 artifact

初始化四个计数器，跳过类型不是 Pagination 的 artifact，并对每个识别到的子类型递增相应的计数器。打印计数结果，不保存修改后的 PDF。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 遍历第一页 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 检查 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 并跳过非 Pagination artifact。
1. 启用 [Artifact::get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 以统计 Watermark、Background、Header 和 Footer。
1. 打印四个计数器。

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

- [提取水印详情](/pdf/zh/cpp/extract-watermarks/)
- [移除水印](/pdf/zh/cpp/remove-watermarks/)
- [移除背景](/pdf/zh/cpp/remove-backgrounds/)
- [删除页眉和页脚](/pdf/zh/cpp/remove-headers-footers/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
