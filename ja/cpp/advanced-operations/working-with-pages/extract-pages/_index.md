---
title: C++ で PDF ページを抽出
linktitle: ページを抽出
type: docs
weight: 60
url: /ja/cpp/extract-pages/
description: 入力ファイルを保持したまま、Aspose.PDF for C++ を使用して、選択した PDF ページを新しいドキュメントにコピーします。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で選択された PDF ページを個別のドキュメントにコピー
Abstract: Aspose.PDF for C++ を使用して、1つまたは複数の PDF ページを新しいドキュメントに抽出する方法を学びます。例では、入力ファイルを保持したまま選択したページをコピーします。
---

C++ 用の Aspose.PDF を使用して、入力ファイルを保持したまま、選択した PDF ページを新しいドキュメントにコピーします。

## 単一のページの抽出

入力 PDF にはページ2が含まれている必要があります。ソース文書は変更されません。

1. 入力 PDF を開き、出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を呼び出して、ページ2を出力文書にコピーしてください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して出力を保存してください。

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

## 複数ページの抽出

入力 PDF は少なくとも3ページ含んでいる必要があります。

1. 入力 PDF を開き、出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. ページ番号2と3を含む配列を作成してください。
1. 指定された順序で選択された各ページに対して [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を呼び出してください。
1. 出力を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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
