---
title: 在 C++ 中提取 PDF 水印详情
linktitle: 提取水印详情
type: docs
weight: 50
url: /zh/cpp/extract-watermarks/
description: 使用 Aspose.PDF for C++ 读取第一页 PDF 中水印分页工件的文本和矩形。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中检查 PDF 水印文本和边界
Abstract: 读取第一页 PDF 上水印工件的属性。示例会打印带有 Watermark 子类型的 Pagination 工件的文本和边界矩形。
---

此示例仅检查第 1 页。它会打印匹配的水印工件属性，而不是导出水印图像或创建单独的 PDF。

输入的 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写的输出路径。

## 读取水印文本和边界

打印匹配首页分页工件的文本和边界。该过滤器仅选择 Watermark 子类型。

1. 使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开输入的 PDF。
1. 在第一页遍历 [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/)。
1. 使用 [Artifact::get_Type()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_type/) 和 [get_Subtype()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_subtype/) 进行过滤。
1. 打印 [Artifact::get_Text()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_text/) 和 [get_Rectangle()](https://reference.aspose.com/pdf/cpp/aspose.pdf/artifact/get_rectangle/)。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Artifacts/Artifact.h>
#include <Aspose.PDF.Cpp/Artifacts/ArtifactCollection.h>

using namespace System;
using namespace Aspose::Pdf;

#include <iostream>
#include <Aspose.PDF.Cpp/Rectangle.h>

void ExtractWatermarkFromPdf(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (auto& artifact : document->get_Pages()->idx_get(1)->get_Artifacts()) {
        if (artifact->get_Type() == Artifact::ArtifactType::Pagination &&
            artifact->get_Subtype() == Artifact::ArtifactSubtype::Watermark) {
            std::cout << artifact->get_Text() << " " << artifact->get_Rectangle()->ToString() << std::endl;
        }
    }
}
```

## 相关工件主题

- [添加水印 ](/pdf/zh/cpp/add-watermarks/)
- [删除水印 ](/pdf/zh/cpp/remove-watermarks/)
- [使用 PDF 工件 ](/pdf/zh/cpp/artifacts/)
