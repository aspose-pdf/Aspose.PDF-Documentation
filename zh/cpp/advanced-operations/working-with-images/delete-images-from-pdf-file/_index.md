---
title: "从 PDF 中使用 C++ 删除图片"
linktitle: "删除图像"
type: docs
weight: 20
url: /zh/cpp/delete-images-from-pdf-file/
description: "使用 Aspose.PDF for C++ 从第一个 PDF 页面中删除第一个图片资源。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "从 PDF 中使用 C++ 删除嵌入式图片资源。"
Abstract: "学习如何使用 Aspose.PDF for C++ 从 PDF 页面中删除图片资源。示例从第一页中删除第一个图片并保存修改后的文档。"
---

使用 Aspose.PDF for C++ 从第一个 PDF 页面中删除第一个图片资源。

## 删除第一个图像资源

PDF 必须包含第 1 页及该页至少一个图像资源。本示例不会遍历每一页或每个图像。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 选择第 1 页并检索其 [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
1. 对图像集合调用 [删除(1)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)。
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
