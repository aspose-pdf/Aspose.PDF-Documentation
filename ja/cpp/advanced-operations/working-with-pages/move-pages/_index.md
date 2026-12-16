---
title: C++ で PDF ページを移動
linktitle: ページを移動
type: docs
weight: 80
url: /ja/cpp/move-pages/
description: ページを新しい PDF に移動するか、Aspose.PDF for C++ を使用してページを元のドキュメントの末尾に移動します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ページを転送し、ドキュメントの順序を変更
Abstract: Aspose.PDF for C++ を使用して、1つまたは複数のページを新しい PDF に移動する方法を学びます。別の例では、2ページ目を元のドキュメントの末尾に移動します。
---

C++ 用の Aspose.PDF を使用して、ページを新しい PDF に移動するか、ページを元のドキュメントの末尾に移動します。

## ページを新しいドキュメントに移動する

異なる sourceOutputFile および outputFile のパスを指定してください。入力にはページ2を含める必要があります。

1. 入力 PDF を開き、宛先 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を呼び出してページ2を宛先にコピーしてください。
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) を呼び出してソースからページ2を削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して、変更されたソースおよび宛先を別々のパスに保存してください。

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

## 複数のページを新しいドキュメントに移動する

少なくとも2ページあり、出力パスが異なる PDF を使用します。

1. 入力の PDF を開き、宛先の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を作成してください。
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使用して、ページ1とページ2を宛先にコピーしてください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して宛先を保存してください。
1. 選択したページ配列をソース上の [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/) に渡してください。
1. 修正済みのソースを sourceOutputFile に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## ページ2を末尾に移動

この例ではページ2を末尾に移動しますが、任意の宛先位置を受け入れません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). を使用してページ2のコピーを追加
1. [Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/delete/). を使用して元のページ2を削除してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で結果を保存してください。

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
