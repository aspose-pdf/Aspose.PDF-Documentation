---
title: 在 C++ 中删除 PDF Bates 编号
linktitle: 删除 Bates 编号
type: docs
weight: 100
url: /zh/cpp/remove-bates-numbering/
description: 使用 Aspose.PDF for C++ 从文档页面集合中删除 Bates 编号。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中从 PDF 页面删除 Bates 标识符
Abstract: 将所有文档页面传递给 PageCollectionExtensions::DeleteBatesNumbering 并保存结果。此操作针对的是 Bates 编号，而非任意页码文本。
---

将整个文档页面集合传递给 DeleteBatesNumbering()。与第一页工件示例不同，此函数会处理整个文档中的 Bates 编号。

配置 SDK 并选择一个可写的输出路径。

## 删除 Bates 编号

通过页面集合扩展方法移除 Bates 编号。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入 PDF。
1. 将文档页面传递给 [PageCollectionExtensions::DeleteBatesNumbering()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollectionextensions/deletebatesnumbering/).。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <Aspose.PDF.Cpp/Artifacts/Pagination/PageCollectionExtensions.h>

void DeleteBatesNumbering(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    PageCollectionExtensions::DeleteBatesNumbering(document->get_Pages());
    document->Save(outputFile);
}
```

## 相关工件主题

- [添加 Bates 编号 ](/pdf/zh/cpp/add-bates-numbering/)
- [使用 PDF 工件 ](/pdf/zh/cpp/artifacts/)
