---
title: PDFのドキュメントをC++で分割
linktitle: PDFのドキュメントを分割
type: docs
weight: 60
url: /ja/cpp/split-pdf-document/
description: Aspose.PDF for C++を使用して、PDFのドキュメントを個別のページ、バランスの取れた部分、ページ範囲、カスタムグループ、または奇数ページと偶数ページに分割します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でPDFのページを範囲とカスタムグループに分割
Abstract: Aspose.PDF for C++を使用してPDFのドキュメントを個別のページ、バランスの取れた部分、または選択した範囲に分割する方法を学びます。この例では、カスタムページグループの作成および奇数ページと偶数ページの分離も行います。
---

PDF ドキュメントを、個別のページ、バランスの取れた部分、ページ範囲、カスタムグループ、または奇数ページと偶数ページに分割します。分割には Aspose.PDF for C++ を使用します。

## 個別のページに分割

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 1から始まるページ番号を順に処理します。
1. 各ページに対して出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). でコピーしてください。
1. 各部分を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) として Page_N.pdf で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocuments(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0}.pdf", pageNumber)));
    }
}
```

## 2つの部分に分割する

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 奇数ページ数の場合、余ったページを最初の部分に割り当てるように中点を計算してください。
1. 各空でない範囲を新しい [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) に [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使用してコピーしてください。
1. 各部分を[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoTwoParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const int midPoint = totalPages / 2 + totalPages % 2;
    for (int partIndex = 1; partIndex <= 2; ++partIndex) {
        auto part = MakeObject<Document>();
        const int startPage = partIndex == 1 ? 1 : midPoint + 1;
        const int endPage = partIndex == 1 ? midPoint : totalPages;
        if (startPage > endPage) {
            continue;
        }
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Part_{0}.pdf", partIndex)));
    }
}
```

## Nページごとに分割する

1. pagesPerPart の値は正の値を要求し、出力ディレクトリを作成します。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 最大Nページまでの連続した範囲をそれぞれ計算してください。
1. 各範囲を新しい [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) に [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使ってコピーしてください。
1. 各部分を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <system/exceptions.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsEveryNPages(String inputFile, String outputDir, int pagesPerPart)
{
    if (pagesPerPart <= 0) {
        throw ArgumentOutOfRangeException(u"pagesPerPart", u"Pages per part must be positive.");
    }
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    int partIndex = 1;
    for (int startPage = 1; startPage <= totalPages;) {
        const int count = Math::Min(pagesPerPart, totalPages - startPage + 1);
        const int endPage = startPage + count - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Every_{0}_Part_{1}.pdf", pagesPerPart, partIndex++)));
        if (endPage == totalPages) {
            break;
        }
        startPage = endPage + 1;
    }
}
```

## ページ範囲で分割

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 供給された範囲 1–3、4–6、および 7 から最終ページまでを使用してください。
1. クリップ範囲の終了をページ数に制限し、空の範囲をスキップします。
1. 各範囲を[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)でコピーし、[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>
#include <array>
#include <utility>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsByPageRanges(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::array<std::pair<int, int>, 3> ranges = {{{1, 3}, {4, 6}, {7, totalPages}}};
    for (std::size_t index = 0; index < ranges.size(); ++index) {
        const int startPage = ranges[index].first;
        const int endPage = Math::Min(ranges[index].second, totalPages);
        if (startPage > endPage) {
            continue;
        }
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Range_{0}_{1}_to_{2}.pdf", static_cast<int>(index + 1), startPage, endPage)));
    }
}
```

## 最初のページを分離する

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページがなくなるときに返却してください。
1. ページ1を新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)にコピーし、[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を使用して、2ページ目から最後までをコピーし、表示されたら保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsFirstPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto firstPage = MakeObject<Document>();
    firstPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(1));
    firstPage->Save(System::IO::Path::Combine(outputDir, u"First_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    auto remainingPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; ++pageNumber) {
        remainingPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    remainingPages->Save(System::IO::Path::Combine(outputDir, u"Remaining_Pages.pdf"));
}
```

## 最後のページを分離する

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページがなくなるときに返却してください。
1. 最後のページを新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)にコピーし、[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。
1. 元の[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/)から最後のページを削除し、前のページが存在する場合はそれを保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsLastPageAndRest(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    auto lastPage = MakeObject<Document>();
    lastPage->get_Pages()->CopyPage(document->get_Pages()->idx_get(totalPages));
    lastPage->Save(System::IO::Path::Combine(outputDir, u"Last_Page.pdf"));
    if (totalPages == 1) {
        return;
    }
    document->get_Pages()->Delete(totalPages);
    document->Save(System::IO::Path::Combine(outputDir, u"Previous_Pages.pdf"));
}
```

## 3つのバランスの取れた部分に分割する

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 最大3つの空でない部分を使用してください。
1. 残りのページを最初の部分に分配します。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を使用して連続する範囲をそれぞれコピーし、[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <system/math.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsIntoThreeParts(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    if (totalPages == 0) {
        return;
    }
    const int partCount = Math::Min(3, totalPages);
    int startPage = 1;
    for (int partIndex = 0; partIndex < partCount; ++partIndex) {
        const int partSize = totalPages / partCount + (partIndex < totalPages % partCount ? 1 : 0);
        if (startPage > totalPages) {
            break;
        }
        const int endPage = startPage + Math::Min(partSize, totalPages - startPage + 1) - 1;
        auto part = MakeObject<Document>();
        for (int pageNumber = startPage; pageNumber <= endPage; ++pageNumber) {
            part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        }
        part->Save(System::IO::Path::Combine(outputDir,
            String::Format(u"Three_Parts_{0}.pdf", partIndex + 1)));
        if (endPage == totalPages) { break; }
        startPage = endPage + 1;
    }
}
```

## カスタムページグループに分割

これらのグループ外のページは省略されます。入力に合わせてグループを調整してください。

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 供給されたグループ {1, 2, 5} および {3, 4, 6, 7} を使用してください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). のみ有効なページ番号をコピーしてください。
1. 各空でないグループを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>
#include <vector>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsCustomPageGroups(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    const std::vector<std::vector<int>> groups = {{1, 2, 5}, {3, 4, 6, 7}};
    int groupIndex = 1;
    for (const auto& group : groups) {
        auto part = MakeObject<Document>();
        for (int pageNumber : group) {
            if (pageNumber >= 1 && pageNumber <= totalPages) {
                part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
            }
        }
        if (part->get_Pages()->get_Count() > 0) {
            part->Save(System::IO::Path::Combine(outputDir,
                String::Format(u"Custom_Group_{0}.pdf", groupIndex)));
        }
        ++groupIndex;
    }
}
```

## パディングされたファイル名で分割

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 各ページを新しい[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)に[PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).でコピーしてください。
1. 各ページを、3桁の最小幅（例：Page_001.pdf）で [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsWithStableFilenames(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    for (int pageNumber = 1; pageNumber <= totalPages; ++pageNumber) {
        auto part = MakeObject<Document>();
        part->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
        part->Save(System::IO::Path::Combine(outputDir, String::Format(u"Page_{0:D3}.pdf", pageNumber)));
    }
}
```

## 奇数ページと偶数ページに分割する

1. 出力ディレクトリを作成してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 奇数ページを1つの [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) に [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). でコピーしてください。
1. 偶数ページを別のドキュメントにコピーしてください。
1. 各空でない結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <system/io/path.h>
#include <filesystem>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SplitDocumentsOddEvenPages(String inputFile, String outputDir)
{
    std::filesystem::create_directories(std::filesystem::path(outputDir.ToWCS()));
    auto document = MakeObject<Document>(inputFile);
    const int totalPages = document->get_Pages()->get_Count();
    auto oddPages = MakeObject<Document>();
    for (int pageNumber = 1; pageNumber <= totalPages; pageNumber += 2) {
        oddPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (oddPages->get_Pages()->get_Count() > 0) {
        oddPages->Save(System::IO::Path::Combine(outputDir, u"Odd_Pages.pdf"));
    }

    auto evenPages = MakeObject<Document>();
    for (int pageNumber = 2; pageNumber <= totalPages; pageNumber += 2) {
        evenPages->get_Pages()->CopyPage(document->get_Pages()->idx_get(pageNumber));
    }
    if (evenPages->get_Pages()->get_Count() > 0) {
        evenPages->Save(System::IO::Path::Combine(outputDir, u"Even_Pages.pdf"));
    }
}
```
