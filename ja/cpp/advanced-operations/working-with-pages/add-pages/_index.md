---
title: C++ で PDF ページを追加する
linktitle: ページの追加
type: docs
weight: 10
url: /ja/cpp/add-pages/
description: Aspose.PDF for C++ を使用して、空白ページを追加したり、特定の位置にページを挿入したり、他の PDF からページをコピーしたりできます。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でPDFにページを追加、挿入、コピー
Abstract: 空白の PDF ページを追加したり、Aspose.PDF for C++ を使用して指定された位置に挿入する方法を学びます。別の例では、別の PDF ドキュメントからページをコピーします。
---

C++ 用の Aspose.PDF を使用して、空白ページを追加したり、特定の位置にページを挿入したり、別の PDF からページをコピーしたりできます。

## 末尾に空白ページの追加

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/) をドキュメント [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). に対して呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。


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

## 空白ページを挿入する

少なくとも1ページある入力 PDF を使用する

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) の位置2で [Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/insert/) を呼び出してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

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

## 別の文書からページのコピー

出力は新しいテキストページと、続いてコピーしたページを含む。

1. 出力 [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、入力 PDF を開いてください。
1. [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/). 付きの最初のページを追加してください。
1. 入力 PDF からページ 1 を追加するために [CopyPage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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
