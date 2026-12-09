---
title: "在 C++ 中移除 PDF 水印伪影"
linktitle: "移除水印"
type: docs
weight: 90
url: /zh/cpp/remove-watermarks/
description: "使用 Aspose.PDF for C++，仅从第 PDF 页中移除水印分页伪影。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中删除 PDF 水印分页伪影"
Abstract: "根据分页类型和水印子类型过滤第一页的伪影，然后删除匹配项。以普通文本、图像或注释形式表示的水印保留在文档中。"
---

示例仅删除第一页上类型为 Pagination 且子类型为 Watermark 的人工制品。以常规页面文本、图像或注释形式存储的可见水印将保留在 PDF 中。它不会扫描或修改其他页面上的人工制品。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 删除水印人工制品

在删除每个匹配的第一页人工制品前，请同时检查其类型和子类型。反向迭代可避免删除后跳过条目。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一页 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 反向迭代至索引 1。
1. 请参阅 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 了解 Pagination，参阅 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 了解 Watermark。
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

- [添加水印](/pdf/zh/cpp/add-watermarks/)
- [提取水印详情](/pdf/zh/cpp/extract-watermarks/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
