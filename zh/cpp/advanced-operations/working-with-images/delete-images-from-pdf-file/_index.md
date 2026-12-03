---
title: 在 C++ 中从 PDF 删除图像
linktitle: 删除图像
type: docs
weight: 20
url: /zh/cpp/delete-images-from-pdf-file/
description: 使用 Aspose.PDF for C++ 删除 PDF 首页的第一个图像资源。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中从 PDF 删除嵌入的图像资源
Abstract: 了解如何使用 Aspose.PDF for C++ 删除 PDF 页面中的图像资源。示例会删除第一页的第一张图像并保存修改后的文档。
---

使用 Aspose.PDF for C++ 删除 PDF 第 1 页的第一个图像资源。

## 删除第一个图像资源

PDF 必须包含第 1 页，并且该页上至少有一个图像资源。本示例未遍历每一页或每个图像。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 选择第 1 页并检索其 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 对图像集合调用 [Delete(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存 PDF。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void DeleteImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Delete(1);
    document->Save(outputFile);
}
```
