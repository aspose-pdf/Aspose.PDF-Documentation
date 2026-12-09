---
title: "在 C++ 中旋转 PDF 页"
linktitle: "旋转页面"
type: docs
weight: 90
url: /zh/cpp/rotate-pages/
description: "使用 Aspose.PDF for C++ 将每 PDF 页的旋转角度设为 90 度。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中将每页 PDF 设为 90 度旋转"
Abstract: "了解如何遍历 PDF 文档，并使用 Aspose.PDF for C++ 设置每页的旋转角度。本示例将每页旋转角度设为 90 度，并保存结果。"
---

使用 Aspose.PDF for C++ 将每 PDF 页的旋转角度设为 90 度。

## 将所有页面设置为 90 度旋转

本示例将旋转角度设置为绝对值 90 度，而非在现有旋转基础上增加 90 度。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 遍历每一个 [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)。
1. 将 Rotate 属性设为 on90（来自 [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/)）。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void RotatePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    for (const auto& page : document->get_Pages()) {
        page->set_Rotate(Rotation::on90);
    }
    document->Save(outputFile);
}
```
