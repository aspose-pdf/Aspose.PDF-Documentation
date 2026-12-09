---
title: "在 C++ 中移动 PDF 页面"
linktitle: "移动页面"
type: docs
weight: 80
url: /zh/cpp/move-pages/
description: "将页面移动到新的 PDF，或使用 Aspose.PDF for C++ 将某页面移至其原始文档的末尾。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中传输 PDF 页面并重新排序文档"
Abstract: "了解如何将一个或多个页面移入一个新的 PDF，使用 Aspose.PDF for C++。另一个示例将第二页移至其原始文档的末尾。"
---

将页面移动到新的 PDF，或使用 Aspose.PDF for C++ 将某页面移至其原始文档的末尾。

## 将页面移至新文档

提供不同的 sourceOutputFile 和 outputFile 路径。输入文档必须包含第 2 页。

1. 打开输入 PDF 并创建目标 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将第 2 页复制到目标文档中。
1. 调用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) 从源文档中移除第 2 页。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 将修改后的源文档和目标文档分别保存到不同路径。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto anotherDocument = MakeObject<Document>();

    anotherDocument->get_Pages()->CopyPage(document->get_Pages()->idx_get(2));
    document->get_Pages()->Delete(2);
    document->Save(sourceOutputFile);
    anotherDocument->Save(outputFile);
}
```

## 将多个页面移动到新文档中

使用一个包含至少两页且输出路径不同的 PDF。

1. 打开输入 PDF 并创建目标 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将第 1 页和第 2 页复制到目标文档中。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存目标文档。
1. 将所选页面数组传递给源文档中的 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/)。
1. 将修改后的源文件保存至 sourceOutputFile，使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <system/array.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MoveBunchPagesFromOneDocumentToAnother(System::String inputFile, System::String sourceOutputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);
    auto dstDocument = MakeObject<Document>();

    auto pages = MakeArray<int32_t>({1, 2});
    for (int pageIndex : pages) {
        dstDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(pageIndex));
    }
    dstDocument->Save(outputFile);
    srcDocument->get_Pages()->Delete(pages);
    srcDocument->Save(sourceOutputFile);
}
```

## 将第 2 页移动至末尾

此示例将第 2 页移动至末尾；不接受任意目标位置。

1. 将输入 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 打开。
1. 使用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 追加第 2 页的副本。
1. 使用 [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) 删除原始第 2 页。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MovePageInNewLocationInSameDocument(System::String inputFile, System::String outputFile)
{
    auto srcDocument = MakeObject<Document>(inputFile);

    srcDocument->get_Pages()->CopyPage(srcDocument->get_Pages()->idx_get(2));
    srcDocument->get_Pages()->Delete(2);
    srcDocument->Save(outputFile);
}
```
