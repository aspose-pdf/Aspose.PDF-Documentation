---
title: 在 C++ 中删除 PDF 水印工件
linktitle: 删除水印
type: docs
weight: 90
url: /zh/cpp/remove-watermarks/
description: 使用 Aspose.PDF for C++ 仅从 PDF 的第一页删除水印分页工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中删除 PDF 水印分页工件
Abstract: 按 Pagination 类型和 Watermark 子类型筛选第一页的工件，然后删除匹配项。以普通文本、图像或批注形式呈现的水印会保留在文档中。
---

此示例仅删除第一页上类型为 Pagination、子类型为 Watermark 的工件。以常规页面文本、图像或批注形式存储的可见水印会保留在 PDF 中。它不会扫描或修改其他页面上的工件。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并在保存 PDF 的示例中使用可写的输出路径。

## 删除水印工件

在删除每个匹配的首页工件之前，检查 Type 和 Subtype。反向迭代可避免删除后跳过条目。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入的 PDF。
1. 获取第一页的 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 向后迭代至索引 1。
1. 检查 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 的值是否为 Pagination，并检查 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 的值是否为 Watermark。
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


void DeleteWatermarkArtifact(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 相关工件主题

- [添加水印 ](/pdf/zh/cpp/add-watermarks/)
- [提取水印详细信息 ](/pdf/zh/cpp/extract-watermarks/)
- [使用 PDF 工件 ](/pdf/zh/cpp/artifacts/)
