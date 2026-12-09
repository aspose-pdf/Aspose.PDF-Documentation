---
title: "在 C++ 中提取 PDF 页"
linktitle: "提取页面"
type: docs
weight: 60
url: /zh/cpp/extract-pages/
description: "将所选 PDF 页复制到一个新文档中，同时保留输入文件（使用 Aspose.PDF for C++）。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "将所选 PDF 页复制到 C++ 中的单独文档"
Abstract: "了解如何使用 Aspose.PDF for C++ 将一页或多页 PDF 提取到新文档中。示例复制了所选页面，同时保留了输入文件。"
---

将所选 PDF 页复制到一个新文档中，同时保留输入文件（使用 Aspose.PDF for C++）。

## 提取单页

输入 PDF 必须包含第 2 页。源文档不会被修改。

1. 打开输入 PDF，并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将第 2 页复制到输出文档中。
1. 保存输出内容至 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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

## 提取多页内容

输入 PDF 必须包含至少三页。

1. 打开输入 PDF，并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建一个包含第 2 页和第 3 页页码的数组。
1. 按照提供的顺序，对每页所选内容调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 保存输出内容至 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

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
