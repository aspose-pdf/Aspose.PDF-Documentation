---
title: "在 C++ 中删除 PDF 页面"
linktitle: "删除页面"
type: docs
weight: 50
url: /zh/cpp/delete-pages/
description: "使用 Aspose.PDF for C++ 从 PDF 文档中删除单页或选定页面集合。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中删除 PDF 的单页或多页"
Abstract: "学习如何使用 Aspose.PDF for C++ 删除一个 PDF 页面或选定的页面集合。删除指定页面后保存修改后的文档。"
---

使用 Aspose.PDF for C++ 从 PDF 文档中删除单页或选定页面集合。

## 删除单页

输入的 PDF 必须包含第 2 页。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 在 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 上调用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) 以删除第 2 页。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeletePage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(2);
    document->Save(outputFile);
}
```

## 删除多个页面

输入 PDF 必须至少包含四页。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 创建一个包含页码 2、3 和 4 的数组。
1. 将该数组传递给 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)（位于 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)）。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Delete(MakeArray<int32_t>({2, 3, 4}));
    document->Save(outputFile);
}
```
