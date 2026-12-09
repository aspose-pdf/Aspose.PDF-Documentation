---
title: "在 C++ 中添加和删除 PDF 书签"
linktitle: "添加和删除书签"
type: docs
weight: 10
url: /zh/cpp/add-and-delete-bookmark/
description: "创建书签和父子大纲层次结构，并使用 Aspose.PDF for C++ 删除一个或所有书签。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "在 C++ 中构建和移除 PDF 书签层次结构"
Abstract: "使用 OutlineItemCollection 和 OutlineCollection 添加和移除 PDF 书签。示例创建页面目标、构建父子层次结构，并按标题删除书签或移除整个大纲树。"
---

PDF 书签是文档大纲树中的条目。这些示例添加指向第 1 页的书签，构建父子层次结构，并移除大纲条目。

在运行保存文件的示例之前，请配置 Aspose.PDF for C++ SDK 并创建输出目录。代码片段保留源包含项、函数参数、坐标和操作设置，但省略了项目运行器头部。

## 添加书签

创建一个粗体斜体的 Test Outline 书签，目标页面为第 1 页。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在文档大纲树中创建一个 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/)。
1. 设置其标题、斜体标志和粗体标志。
1. 分配一个 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/)，目标页面为第 1 页。
1. 使用 [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/) 添加该项。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Annotations;

void AddBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Test Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);
    pdfOutline->set_Action(MakeObject<GoToAction>(document->get_Pages()->idx_get(1)));

    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## 添加一个子书签

创建一个粗体斜体的父级大纲，其中包含一个嵌套的子级大纲。此示例在不为任一项目分配目标或操作的情况下构建层级结构。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 创建父级和子级 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 对象。
1. 设置它们的标题和文本样式。
1. 使用 [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/) 将子级添加到父级。
1. 使用 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/) 将父级添加到文档。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddChildBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto pdfOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfOutline->set_Title(u"Parent Outline");
    pdfOutline->set_Italic(true);
    pdfOutline->set_Bold(true);

    auto pdfChildOutline = MakeObject<OutlineItemCollection>(document->get_Outlines());
    pdfChildOutline->set_Title(u"Child Outline");
    pdfChildOutline->set_Italic(true);
    pdfChildOutline->set_Bold(true);

    pdfOutline->Add(pdfChildOutline);
    document->get_Outlines()->Add(pdfOutline);
    document->Save(outputFile);
}
```

## 通过标题删除书签

使用基于标题的重载删除名为 Child Outline 的大纲条目。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 获取文档 [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/)。
1. 使用 Child Outline 调用 [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmark(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete(u"Child Outline");
    document->Save(outputFile);
}
```

## 删除所有书签

使用无参数的 Delete() 重载删除文档大纲条目。

1. 打开输入 PDF，使用 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 在文档大纲集合上调用 [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/)。
1. 使用 [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void DeleteBookmarks(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    document->get_Outlines()->Delete();
    document->Save(outputFile);
}
```
