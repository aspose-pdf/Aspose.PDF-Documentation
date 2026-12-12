---
title: C++ で PDF ブックマークの追加と削除
linktitle: ブックマークの追加と削除
type: docs
weight: 10
url: /ja/cpp/add-and-delete-bookmark/
description: Aspose.PDF for C++ を使用して、ブックマークと親子アウトライン階層を作成し、1つまたはすべてのブックマークを削除します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ブックマーク階層の構築および削除
Abstract: OutlineItemCollection と OutlineCollection を使用して、PDF ブックマークを追加および削除します。サンプルでは、ページ先行きを作成し、親子階層を構築し、タイトルでブックマークを削除するか、アウトラインツリー全体を削除します。
---

PDF ブックマークは、ドキュメントのアウトラインツリー内のエントリです。これらの例では、ページ 1 を対象としたブックマークを追加し、親子階層を構築し、アウトラインエントリを削除します。

C++ SDK の Aspose.PDF を設定し、ファイルを保存するサンプルを実行する前に出力ディレクトリを作成してください。スニペットは、プロジェクトランナーヘッダーを省略し、ソースのインクルード、関数パラメータ、座標、およびアクション設定をそのまま保持します。

## ブックマークの追加

ページ1をターゲットとする、太字で斜体の「Test Outline」ブックマークを作成します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). で開いてください。
1. ドキュメントアウトラインツリーに [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) を作成してください。
1. そのタイトル、斜体フラグ、および太字フラグを設定してください。
1. 1 ページをターゲットとする [GoToAction](https://reference.aspose.com/pdf/cpp/aspose.pdf.annotations/gotoaction/) を割り当てます。
1. [OutlineCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/add/). で項目を追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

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

## 子のブックマークの追加

太字かつ斜体のネストされた子のアウトラインを持つ親のアウトラインを作成します。このサンプルでは、いずれの項目にも宛先またはアクションを割り当てることなく階層を構築します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. 親オブジェクトおよび子オブジェクト [OutlineItemCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/) を作成してください。
1. それらのタイトルおよびテキストスタイルを設定してください。
1. [OutlineItemCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlineitemcollection/add/). を使用して、子を親に追加してください。
1. [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). を使用して、親をドキュメントに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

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

## タイトルでブックマークの削除

タイトルに基づくオーバーロードを使用して、「Child Outline」という名前のアウトラインエントリを削除します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. ドキュメント [Outlines](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/get_outlines/). を取得してください。
1. Child Outline を使用して [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) を呼び出してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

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

## すべてのブックマークの削除

引数なしの Delete() オーバーロードを使用して、ドキュメントの概要エントリを削除します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). を使用して入力 PDF を開いてください。
1. ドキュメントの概要コレクションに対して [OutlineCollection::Delete()](https://reference.aspose.com/pdf/cpp/aspose.pdf/outlinecollection/delete/) を呼び出してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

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
