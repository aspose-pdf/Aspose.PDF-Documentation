---
title: "在 C++ 中移除 PDF 背景艺术效果"
linktitle: "移除背景"
type: docs
weight: 80
url: /zh/cpp/remove-backgrounds/
description: "使用 PDF 从第 Aspose.PDF for C++ 页删除背景分页伪影。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "用 C++ 删除背景分页伪影"
Abstract: "从第 1 页删除类型为 Pagination 且子类型为 Background 的伪影。示例在保存文档前会反向遍历伪影集合。"
---

该示例仅处理第一页，并删除类型为 Pagination 且子类型为 Background 的伪影。以普通页面文本、图像或注释形式存储的类似背景内容不在该过滤器范围内。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 删除背景伪影

从第 1 页删除子类型为 Background 的分页伪影。反向迭代可避免在集合缩小过程中跳过项目。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取第一页 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 反向迭代至索引 1。
1. 查看 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 了解分页，查看 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 了解背景。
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


void RemoveBackground(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto artifacts = document->get_Pages()->idx_get(1)->get_Artifacts();
    for (int i = artifacts->get_Count(); i >= 1; --i) {
        auto artifact = artifacts->idx_get(i);
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Background) {
            artifacts->Delete(artifact);
        }
    }
    document->Save(outputFile);
}
```

## 相关工件主题

- [添加背景](/pdf/zh/cpp/add-backgrounds/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
