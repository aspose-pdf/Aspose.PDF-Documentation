---
title: 在 C++ 中添加 PDF 页面
linktitle: 添加页面
type: docs
weight: 10
url: /zh/cpp/add-pages/
description: 使用 Aspose.PDF for C++ 添加空白页，在特定位置插入页面，或从另一个 PDF 复制页面。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中追加、插入和复制 PDF 页面
Abstract: 了解如何使用 Aspose.PDF for C++ 追加空白 PDF 页面或在指定位置插入页面。另一个示例演示从另一 PDF 文档复制页面。
---

使用 Aspose.PDF for C++ 添加空白页，在特定位置插入页面，或从另一个 PDF 复制页面。

## 在末尾添加空白页

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在文档 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 上调用 [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddEmptyPageToEnd(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->Save(outputFile);
}
```

## 插入空白页

使用至少包含一页的输入 PDF。

1. 将输入 PDF 打开为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在位置 2 对 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 调用 [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void InsertEmptyPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Insert(2);
    document->Save(outputFile);
}
```

## 从另一个文档复制页面

输出包含一个新的文字页面，随后是复制的页面。

1. 创建一个输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 并打开输入 PDF。
1. 添加第一页，带有 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/).。
1. 调用 [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 将输入 PDF 的第 1 页追加。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageFromAnotherDocument(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>();
    auto anotherDocument = MakeObject<Document>(inputFile);

    document->get_Pages()->Add()->get_Paragraphs()->Add(MakeObject<TextFragment>(u"This is first page!"));
    document->get_Pages()->CopyPage(anotherDocument->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```
