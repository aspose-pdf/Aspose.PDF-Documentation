---
title: "C++でHello World PDFを作成する"
linktitle: "Hello Worldの例"
type: docs
weight: 20
url: /ja/cpp/hello-world-example/
description: "C++でPDFを作成し、Aspose.PDFを使用して指定した座標にスタイルを適用した「Hello, world!」のテキストを追加し、ドキュメントを保存する方法を学びます。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "ステップ・バイ・ステップのC++ PDFテキスト例"
Abstract: "PDFページを作成し、Aspose.PDF for C++を使用して明示的な座標にスタイルを適用したTextFragmentを追加します。この例では、ドキュメントを保存する前に、Times New Roman、12ポイントサイズ、黄色のテキスト、青い背景を適用します。"
---

このチュートリアルでは、Aspose.PDF for C++ を使用して C++ で PDF ドキュメントを作成します。サンプルでは、ページを作成し、座標 (100, 600) にテキスト「Hello, world!」を追加し、12 ポイントの Times New Roman を適用して、結果を PDF ファイルとして保存します。

この例をデスクトップ、コンソール、サーバーアプリケーションでのPDF生成の出発点としてご活用ください。また、テキストの配置およびフォントおよび背景プロパティの変更に関する基本的なワークフローも示しています。

## 前提条件

- C++ プロジェクトで Aspose.PDF for C++ SDK のヘッダーとライブラリを設定してください。
- アプリケーションの実行環境で Times New Roman フォントを使用できるようにしてください。
- 出力 PDF の書き込み先パスを用意してください。

プロジェクトのセットアップ手順については、[Aspose.PDF for C++ のインストール](/pdf/ja/cpp/installation/)を参照してください。

## PDF の作成

`SimpleExample` 関数は、次の手順を実行します。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成してください。
1. [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/)を使用して新しいページを追加してください。
1. 「Hello, world!」というテキストを含む [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を作成してください。
1. [Position](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/position/) を使用して、フラグメントの位置を (100, 600) に設定してください。
1. [TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) でフォントサイズを 12 ポイントに設定し、[FontRepository::FindFont()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/findfont/) を使用して Times New Roman を取得してください。
1. [Color](https://reference.aspose.com/pdf/cpp/aspose.pdf/color/) から、青い背景と黄色の前景を設定してください。
1. [AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/) を使用してページ用の [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) を作成し、テキストを追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用してドキュメントを `outputFile` に保存してください。

## C++ のコード例

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}
```

## 実行して検証

`SimpleExample(outputFile)` に書き込み可能な出力パスを渡してアプリケーションを実行し、生成された PDF を開きます。リクエストされた場所に「Hello, world!」が表示され、テキスト色と背景色が設定値と一致することを確認してください。

## 次のステップ

- [画像、テキスト、および表を含む PDF を作成する](/pdf/ja/cpp/complex-pdf-example/)：1つのドキュメント内で複数のコンテンツタイプを組み合わせる
- [C++ で PDF ドキュメントを作成する](/pdf/ja/cpp/working-with-documents/) で、追加のドキュメント作成オプションを確認してください。
