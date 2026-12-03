---
title: 在 C++ 中提取 PDF 页面
linktitle: 提取页面
type: docs
weight: 60
url: /zh/cpp/extract-pages/
description: 使用 Aspose.PDF for C++ 将选定的 PDF 页面复制到新文档中，同时保留输入文件。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中将选定的 PDF 页面复制到单独的文档
Abstract: 了解如何使用 Aspose.PDF for C++ 将一个或多个 PDF 页面提取到新文档中。示例在保留输入文件的同时复制选定的页面。
---

使用 Aspose.PDF for C++ 将选定的 PDF 页面复制到新文档中，同时保留输入文件。

## 提取单个页面

输入的 PDF 必须包含第 2 页。源文档未被修改。

1. 打开输入 PDF 并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将第 2 页复制到输出文档中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractPage(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    dstDocument->Save(outputFile);
}
```

## 提取多个页面

输入的 PDF 必须至少包含三页。

1. 打开输入 PDF 并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个包含页码 2 和 3 的数组。
1. 按提供的顺序，对每个选定的页面调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存输出。

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractBunchPages(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({2, 3});
    for (int pageIndex : pages) {
        anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageIndex));
    }
    anotherDocument->Save(outputFile);
}
```
