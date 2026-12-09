---
title: "在 C++ 中移除 PDF 的页眉和页脚伪影"
linktitle: "删除页眉和页脚"
type: docs
weight: 110
url: /zh/cpp/remove-headers-footers/
description: "使用 Aspose.PDF for C++ 从第 PDF 页移除页眉和页脚分页伪影。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中删除 PDF 的页眉和页脚分页伪影"
Abstract: "移除被分类为分页且子类型为页眉或页脚的第一页伪影。示例保留其他伪影分类和普通页面内容。"
---

该示例仅处理第 1 页，并移除子类型为页眉或页脚的分页伪影。仅外观类似页眉或页脚的文本、图像或注释不会被此过滤器选中。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 删除页眉和页脚伪影

从第一页中移除页眉和页脚的分页伪影。其他伪影类型和子类型保留在集合中。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一页 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 反向迭代至索引 1。
1. 请参阅 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 了解分页相关内容，以及 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 了解页眉或页脚相关内容。
1. 删除与 [ArtifactCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/delete/) 匹配的内容。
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

- [添加页眉和页脚](/pdf/zh/cpp/artifacts-header-footer/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
