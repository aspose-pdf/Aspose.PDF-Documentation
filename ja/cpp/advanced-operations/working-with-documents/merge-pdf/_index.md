---
title: PDF ドキュメントを C++ でマージする
linktitle: PDF ドキュメントをマージする
type: docs
weight: 40
url: /ja/cpp/merge-pdf-documents/
description: PDF ファイルを順序通りに統合し、選択した範囲をマージし、ページを挿入または交互に配置し、Aspose.PDF for C++ を使用してセクション区切りとブックマークを追加します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PDF ファイル、ページ範囲、およびブックマーク付きセクションを C++ で統合する
Abstract: PDF ドキュメントと選択したページ範囲を Aspose.PDF for C++ を使用して統合する方法を学びます。この例では、ドキュメントの挿入、ページの交互配置、およびセクション区切りとブックマークの追加を行います。
---

PDF ファイルを順番に統合し、選択した範囲を統合し、ページを挿入または交互に挿入し、セクション区切りとブックマークを Aspose.PDF for C++ で追加します。

## 2つのPDFの結合

1. 両方の入力ファイルを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)オブジェクトとして開いてください。
1. 第二のドキュメントのページを第一のドキュメントに[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).で追加してください
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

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

## 複数のPDFの結合

ヘルパーはページ範囲を利用可能なページに制限します。std::vectorを使用する関数を統合する際は、標準のvectorヘッダーを含めてください。

1. 入力ファイル一覧が空でないことを確認してください。
1. 出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. 提供された順序で各入力ファイルを開いてください。
1. appendPageRange() および [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使用してすべてのページをコピーしてください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## 選択したページ範囲を統合する

ヘルパーは各範囲をソースページ数にクリップし、空の範囲をスキップします。

1. 両方の入力PDFを開き、出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. 最初の入力からページ1〜2を[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).でコピーしてください。
1. 2番目の入力から2〜3ページをコピーしてください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

## ページ位置にドキュメントを挿入する

先頭にゼロ挿入；ベースページ数は末尾に挿入します。

1. ベースと挿入されたPDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)オブジェクトとして開いてください。
1. Clamp insertAfterPage を、0 から基本ページ数までの範囲に制限します。
1. 挿入ポイントの前にベースページをコピーします [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. 挿入された PDF のすべてのページをコピーした後、残りの基本ページをコピーしてください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

## 交互のページの結合

1. 両方の入力PDFを開き、出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. より大きなページ数まで繰り返します。
1. 最初の入力から利用可能なページをコピーし、その後、2つ目の入力から対応するページをコピーします。[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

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

## セクションの区切りとブックマークの追加

この例では、新しいセクションブックマークを作成します。ソース文書のアウトラインツリーを明示的にコピーすることは行いません。

1. 入力リストを確認し、出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. 各入力ごとに[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を含む仕切りページを追加してください。
1. [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/). を使用して、区切り文字を指す [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) ブックマークを作成してください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).で入力ページをコピーしてください。
1. ソースにページがある場合、最初のコンテンツページを指す子ブックマークを追加してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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
