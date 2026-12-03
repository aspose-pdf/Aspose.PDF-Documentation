---
title: 在 C++ 中合并 PDF 文档
linktitle: 合并 PDF 文档
type: docs
weight: 40
url: /zh/cpp/merge-pdf-documents/
description: 使用 Aspose.PDF for C++ 按顺序组合 PDF 文件、合并选定范围、插入或交替页面，并添加节分隔符和书签。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 在 C++ 中组合 PDF 文件、页面范围和带书签的章节
Abstract: 学习如何使用 Aspose.PDF for C++ 合并 PDF 文档和选定的页面范围。示例演示了插入文档、交替页面以及添加章节分隔符和书签。
---

按顺序合并 PDF 文件，合并选定的范围，插入或交替页面，并使用 Aspose.PDF for C++ 添加章节分隔符和书签。

## 合并两个 PDF

1. 将两个输入文件作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象打开。
1. 将第二个文档的页面追加到第一个文档，使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeTwoDocuments(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    document1->get_Pages()->Add(document2->get_Pages());
    document1->Save(outputFile);
}
```

## 合并多个 PDF

此助手将页面范围限制在可用页面内。集成使用 std::vector 的函数时，请包含标准 vector 头文件。

1. 检查输入文件列表是否不为空。
1. 创建一个输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 按提供的顺序打开每个输入文件。
1. 使用 appendPageRange() 复制所有页面并 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;


static void appendPageRange(SharedPtr<Document> sourceDocument, SharedPtr<Document> destinationDocument, int startPage, int endPage) {
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }

    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }

    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeMultipleDocuments(const std::vector<System::String>& inputFiles, String outputFile) {
    if (inputFiles.empty()) {
        throw ArgumentException(u"At least one input document is required.");
    }

    auto outputDocument = MakeObject<Document>();
    for (String inputFile : inputFiles) {
        auto sourceDocument = MakeObject<Document>(inputFile);
        appendPageRange(sourceDocument, outputDocument, 1, sourceDocument->get_Pages()->get_Count());
    }
    outputDocument->Save(outputFile);
}
```

## 合并选定的页面范围

此辅助工具将每个范围裁剪至源页面计数，并跳过空范围。

1. 打开两个输入 PDF 并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 复制第一个输入的第 1–2 页。
1. 复制第二个输入的第 2-3 页。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeSelectedPageRanges(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    appendPageRange(document1, outputDocument, 1, 2);
    appendPageRange(document2, outputDocument, 2, 3);
    outputDocument->Save(outputFile);
}
```

## 在页面位置插入文档

在开头插入零；在结尾插入基础页数。

1. 打开基础 PDF 和插入的 PDF 作为 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) 对象。
1. 将 insertAfterPage 限制在零到基页数的范围内。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 在插入点之前复制基础页面。
1. 从插入的 PDF 中复制所有页面，然后复制其余的基础页面。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeInsertDocumentAtPosition(String inputFile1, String inputFile2, int insertAfterPage, String outputFile) {
    auto baseDocument = MakeObject<Document>(inputFile1);
    auto insertDocument = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    int baseTotalPages = baseDocument->get_Pages()->get_Count();
    int insertIndex = Math::Max(0, Math::Min(insertAfterPage, baseTotalPages));

    appendPageRange(baseDocument, outputDocument, 1, insertIndex);
    appendPageRange(insertDocument, outputDocument, 1, insertDocument->get_Pages()->get_Count());
    appendPageRange(baseDocument, outputDocument, insertIndex + 1, baseTotalPages);

    outputDocument->Save(outputFile);
}
```

## 合并交替页面

1. 打开两个输入 PDF 并创建一个输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 迭代至更大的页数。
1. 从第一个输入中复制一个可用页面，然后从第二个输入中复制对应的页面，使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)。
1. 将结果保存为 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)。

```cpp
#include <system/string.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void MergeAlternatingPages(String inputFile1, String inputFile2, String outputFile) {
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto outputDocument = MakeObject<Document>();
    int document1Pages = document1->get_Pages()->get_Count();
    int document2Pages = document2->get_Pages()->get_Count();
    int maxPages = Math::Max(document1Pages, document2Pages);

    for (int pageNumber = 1; pageNumber <= maxPages; pageNumber++) {
        if (pageNumber <= document1Pages) {
            outputDocument->get_Pages()->CopyPage(document1->get_Pages()->idx_get(pageNumber));
        }
        if (pageNumber <= document2Pages) {
            outputDocument->get_Pages()->CopyPage(document2->get_Pages()->idx_get(pageNumber));
        }
    }

    outputDocument->Save(outputFile);
}
```

## 添加章节分隔符和书签

此示例创建新的章节书签；它并未明确复制源文档的提纲树。

1. 检查输入列表并创建输出 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)。
1. 为每个输入添加一个包含 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 的分隔页。
1. 使用 [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) 创建指向分隔符的 [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) 书签。
1. 使用 [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) 复制输入页面。
1. 当源文档有页面时，添加指向第一页内容的子书签。
1. 使用 [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) 保存结果。

```cpp
#include <system/string.h>
#include <system/exceptions.h>
#include <system/math.h>
#include <system/console.h>
#include <system/collections/list.h>
#include <system/io/path.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineCollection.h>
#include <Aspose.PDF.Cpp/Outlines/OutlineItemCollection.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/GoToAction.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Annotations;

static void appendPageRange(SharedPtr<Aspose::Pdf::Document> sourceDocument, SharedPtr<Aspose::Pdf::Document> destinationDocument, int startPage, int endPage)
{
    int totalPages = sourceDocument->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    int start = Math::Max(1, startPage);
    int end = Math::Min(endPage, totalPages);
    if (start > end) {
        return;
    }
    for (int pageNumber = start; pageNumber <= end; pageNumber++) {
        auto page = sourceDocument->get_Pages()->idx_get(pageNumber);
        destinationDocument->get_Pages()->CopyPage(page);
    }
}

void MergeWithSectionSeparatorsAndBookmarks(const std::vector<System::String>& inputFiles, String outputFile) {
    if (inputFiles.empty()) {
        throw ArgumentException(u"At least one input document is required.");
    }
    auto outputDocument = MakeObject<Document>();
    int sectionIndex = 1;
    for (auto& inputFile : inputFiles) {
        auto sourceDocument = MakeObject<Document>(inputFile);
        int sourcePageCount = sourceDocument->get_Pages()->get_Count();
        auto separatorPage = outputDocument->get_Pages()->Add();
        auto inputFileName = System::IO::Path::GetFileNameWithoutExtension(inputFile);
        separatorPage->get_Paragraphs()->Add(MakeObject<TextFragment>(
            String::Format(u"Section {0}: {1}", sectionIndex, inputFileName)));

        auto sectionBookmark = MakeObject<OutlineItemCollection>(outputDocument->get_Outlines());
        sectionBookmark->set_Title(String::Format(u"Section {0}", sectionIndex));
        sectionBookmark->set_Action(MakeObject<GoToAction>(separatorPage));
        outputDocument->get_Outlines()->Add(sectionBookmark);

        int firstContentPageNumber = outputDocument->get_Pages()->get_Count() + 1;
        appendPageRange(sourceDocument, outputDocument, 1, sourcePageCount);

        if (sourcePageCount > 0 && firstContentPageNumber <= outputDocument->get_Pages()->get_Count()) {
            auto contentBookmark = MakeObject<OutlineItemCollection>(outputDocument->get_Outlines());
            contentBookmark->set_Title(String::Format(u"Section {0} Content", sectionIndex));
            contentBookmark->set_Action(MakeObject<GoToAction>(outputDocument->get_Pages()->idx_get(firstContentPageNumber)));
            sectionBookmark->Add(contentBookmark);
        }
        sectionIndex++;
    }

    outputDocument->Save(outputFile);
}
```
