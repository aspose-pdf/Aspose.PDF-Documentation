---
title: 在 C++ 中删除 PDF 页眉和页脚工件
linktitle: 删除页眉和页脚
type: docs
weight: 110
url: /zh/cpp/remove-headers-footers/
description: 使用 Aspose.PDF for C++ 从首个 PDF 页面删除页眉和页脚分页工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中删除 PDF 页眉和页脚分页工件
Abstract: 删除分类为 Pagination 且具有 Header 或 Footer 子类型的首页工件。示例保留其他工件分类和普通页面内容。
---

示例仅处理第 1 页，并删除具有 Header 或 Footer 子类型的 Pagination 工件。仅看起来像 Header 或 Footer 的文本、图像或注释不会被此过滤器选中。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写的输出路径。

## 删除页眉和页脚工件

从第一页中移除页眉和页脚分页工件。其他工件类型和子类型保留在集合中。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取第一页的 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 向后迭代到索引 1。
1. 检查 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 以获取分页信息，并检查 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 以获取页眉或页脚。
1. 使用 [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/) 删除匹配项。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;


void DeleteHeaderFooterArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            (artifact->get_Subtype() == Artifact::ArtifactSubtype::Header
                || artifact->get_Subtype() == Artifact::ArtifactSubtype::Footer)) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 相关工件主题

- [添加页眉和页脚 ](/pdf/zh/cpp/artifacts-header-footer/)
- [处理 PDF 工件 ](/pdf/zh/cpp/artifacts/)
