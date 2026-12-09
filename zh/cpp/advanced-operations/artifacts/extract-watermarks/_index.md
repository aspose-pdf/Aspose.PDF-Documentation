---
title: "用 C++ 提取 PDF 水印详情"
linktitle: "提取水印详情"
type: docs
weight: 50
url: /zh/cpp/extract-watermarks/
description: "使用 Aspose.PDF for C++ 读取第 PDF 页上水印分页伪像的文本和矩形。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "检查 PDF 水印文本和边界（C++）"
Abstract: "读取第 PDF 页上的水印伪像属性。示例打印具有水印子类型的分页伪像的文本和边界矩形。"
---

本示例仅检查第 1 页。它打印匹配水印伪像的属性，而不是导出水印图像或创建单独的 PDF。

输入 PDF 必须至少包含一页。配置 Aspose.PDF for C++ SDK，并为保存 PDF 的示例使用可写输出路径。

## 读取水印文本和边界

打印匹配第一页面分页艺术效果的文本和边界。该过滤器仅选择水印子类型。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在第一页上遍历 [Page::get_Artifacts()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/get_artifacts/)。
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

- [添加水印](/pdf/zh/cpp/add-watermarks/)
- [移除水印](/pdf/zh/cpp/remove-watermarks/)
- [操作 PDF 工件](/pdf/zh/cpp/artifacts/)
