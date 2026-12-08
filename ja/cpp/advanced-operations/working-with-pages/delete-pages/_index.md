---
title: C++ で PDF ページを削除する
linktitle: ページの削除
type: docs
weight: 50
url: /ja/cpp/delete-pages/
description: PDF ドキュメントから1ページまたは選択したページのセットを Aspose.PDF for C++ を使用して削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF から単一ページまたは複数ページを削除する
Abstract: PDF のページを 1 枚、または選択したページのセットを Aspose.PDF for C++ を使って削除する方法を学びましょう。指定されたページを削除した後、変更されたドキュメントを保存します。
---

Aspose.PDF for C++ を使用して、PDF ドキュメントから 1 ページまたは選択したページのセットを削除します。

## 単一のページの削除

入力 PDF にはページ 2 が含まれている必要があります。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) のページ2に対して [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

## 複数のページの削除

入力 PDF は少なくとも4ページを含む必要があります。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ番号2、3、4を含む配列を作成してください。
1. 配列を [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). 上の [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) に渡してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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
