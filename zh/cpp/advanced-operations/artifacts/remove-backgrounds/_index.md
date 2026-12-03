---
title: 在 C++ 中移除 PDF 背景工件
linktitle: 移除背景
type: docs
weight: 80
url: /zh/cpp/remove-backgrounds/
description: 使用 Aspose.PDF for C++ 从第一页 PDF 中移除背景分页工件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中删除背景分页工件
Abstract: 从第 1 页移除分类为分页和背景的工件。示例在保存文档之前向后遍历工件集合。
---

示例仅处理第一页，并删除类型为分页且子类型为背景的工件。以普通页面文本、图像或注释形式存储的类似背景的内容不在此过滤范围内。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK 并为保存 PDF 的示例使用可写的输出路径。

## 去除背景工件

从第 1 页删除具有 Background 子类型的分页工件。逆向迭代可避免在集合缩小时跳过项目。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 获取第一页的 [Artifacts](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/) 集合。
1. 从 [ArtifactCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifactcollection/get_count/) 向后遍历至索引 1。
1. 检查 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 以获取分页，检查 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 以获取背景。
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

- [添加背景 ](/pdf/zh/cpp/add-backgrounds/)
- [使用 PDF 工件 ](/pdf/zh/cpp/artifacts/)
