---
title: PDFのレイアウトにFloatingBoxをC++で使用する
linktitle: FloatingBoxの使用
type: docs
weight: 30
url: /ja/cpp/floating-box/
description: C++を使用して、境界線、列、背景色、オフセット、配置を持つFloatingBoxコンテナをPDFドキュメント内に作成する。
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でフローティングテキストコンテナおよび列レイアウトを構築する
Abstract: Aspose.PDF for C++を使用してFloatingBoxコンテナ内にテキストを配置する。境界線、列幅と間隔、背景色、絶対位置指定、および水平・垂直方向の配置を設定する。
---

FloatingBox（フローティングボックス）は、設定可能なコンテナ内に段落をグループ化します。境界線付きのテキストブロック、カラムレイアウト、背景、ページ上の配置コンテンツに使用します。以下の各例は、新しいPDFドキュメントを作成します。

## 開始する前に

Aspose.PDF for C++ を使用して C++ プロジェクトを構成し、利用可能な場合はライセンスを適用してください。これらのスニペットは、提供された例から独立した関数としてadaptedされたものであり、 example-project のヘッダーおよび名前空間修飾は削除されていますが、PDF 操作は保持されています。各関数に示されているヘッダーを含め、アプリケーションからその関数を呼び出してください。必要に応じて、ヘルパー関数は同じブロック内に含まれています。

宛先の PDF パスを `outputFile` として渡します。ほとんどの関数は独自のテキストを作成し、`inputFile` を使用しません。テキスト、画像、フォントを読み込む例外的な関数は以下に説明します。各例で指定されているフォントが利用可能であることを確認してください。

ここで使用されている主なAPIは [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/), [ColumnInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/columninfo/), [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/). です。

## 基本的なFloatingBoxの使用

### 境界線付きのテキストコンテナの作成

400×30ポイントのFloatingBoxを作成し、濃い緑色の枠線を設定し、繰り返しを無効にして、ボックスをページの段落に追加する前にテキストフラグメントを追加してください。

1. ページと400×30ポイントの[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)（暗緑色の枠線付き）を作成してください。
1. ボックスの繰り返しを無効化し、ボックスにテキスト断片を追加し、そのボックスをページの段落に追加します。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateAndAddFloatingBox(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->set_IsNeedRepeating(false);
    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## マルチカラム対応

### テキストを三段組みで流す

ページ幅、余白、および10ポイントのギャップから列幅を計算します。繰り返し使用されるFloatingBoxに3つの列を設定し、指定された段落のコピーを10個追加します。

1. ページを作成し、ページ幅、余白、および10ポイントのギャップから列幅を計算してください。
1. 3つの列と計算された幅および間隔を持つ繰り返し[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)を設定してください。
1. ボックスに段落を10個追加し、ボックスをページに追加してください。
1. PDF から `outputFile` までを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        box->get_Paragraphs()->Add(MakeObject<TextFragment>(phrase));
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### 各段落を列の先頭から始めます

同じ3列のレイアウトを使用し、各追加されたフラグメントに対して IsFirstParagraphInColumn を設定して、列の先頭での開始を強制してください。

1. ページを作成し、3つの列を10ポイントの間隔で区切った繰り返し[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)を設定してください。
1. ボックスに追加する前に、各フラグメントで [IsFirstParagraphInColumn](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) を有効にしてください。
1. ページの段落にボックスを追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void MultiColumnLayout2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_PageInfo()->set_Margin(MakeObject<MarginInfo>(36, 18, 36, 18));

    int columnCount = 3;
    int spacing = 10;
    double width = page->get_PageInfo()->get_Width() - page->get_PageInfo()->get_Margin()->get_Left() -
                   page->get_PageInfo()->get_Margin()->get_Right() - (columnCount - 1) * spacing;
    double columnWidth = width / 3;

    auto box = MakeObject<FloatingBox>();
    box->set_IsNeedRepeating(true);
    box->get_ColumnInfo()->set_ColumnWidths(String::Format(u"{0}", columnWidth) + String(u" ") +
                                            String::Format(u"{0}", columnWidth) + String(u" ") +
                                            columnWidth);
    box->get_ColumnInfo()->set_ColumnSpacing(String::Format(u"{0}", spacing));
    box->get_ColumnInfo()->set_ColumnCount(3);

    String phrase = String(u"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce quam odio, "
                           u"sollicitudin ac mauris vel, suscipit pellentesque nisi.");
    for (int i = 0; i < 10; i++)
    {
        auto text = MakeObject<TextFragment>(phrase);
        text->set_IsFirstParagraphInColumn(true);
        box->get_Paragraphs()->Add(text);
    }

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

## 背景と位置付け

### 背景色の設定

背景色を薄い緑色にし、繰り返しを無効化した、幅400×高さ30のボックスを作成します。

1. ページと400×30ポイントの[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)（背景色：薄い緑色）を作成してください。
1. 繰り返しを無効にし、ボックスにテキストを追加し、そのボックスをページの段落に追加します。
1. PDF から `outputFile` へ [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void BackgroundSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_BackgroundColor(Color::get_LightGreen());
    box->set_IsNeedRepeating(false);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example")));

    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### オフセット付きでボックスを配置する

Top を 45、Left を 15 に設定し、絶対位置指定を選択し、2 つの通常のテキストフレーム間に枠線付きのボックスを追加します。

1. [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) の境界線付きのものを作成し、それにテキスト断片を追加してください。
1. `Top` を 45、`Left` を 15、および位置指定モードを `Absolute` に設定してください。
1. ページの段落内にある2つのテキスト断片の間にボックスを挿入します。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/ParagraphPositioningMode.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void OffsetSupport(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto box = MakeObject<FloatingBox>(400, 30);
    box->set_Top(45);
    box->set_Left(15);
    box->set_PositioningMode(ParagraphPositioningMode::Absolute);
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, 1.5f, Color::get_DarkGreen()));
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 1")));

    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 2")));
    page->get_Paragraphs()->Add(box);
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"text example 3")));

    document->Save(outputFile);
}
```

### フロートコンテナを整列

右揃えに配置された、3つの罫線付きの100ポイント×100ポイントのボックスを作成してください。下揃え、中央揃え、上揃えの垂直方向の配置を比較してください。

1. [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) を作成し、3つの境界線付きの100ポイント×100ポイントのボックスをテキストと共に配置します。
1. ボックスを右揃えにし、垂直方向の配置をそれぞれ下、中央、上に設定してください。
1. 3つのボックスすべてをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/VerticalAlignment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AlignTextToFloat(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto floatBox = MakeObject<FloatingBox>(100, 100);
    floatBox->set_VerticalAlignment(VerticalAlignment::Bottom);
    floatBox->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_bottom")));
    floatBox->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox);

    auto floatBox2 = MakeObject<FloatingBox>(100, 100);
    floatBox2->set_VerticalAlignment(VerticalAlignment::Center);
    floatBox2->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox2->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_center")));
    floatBox2->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox2);

    auto floatBox3 = MakeObject<FloatingBox>(100, 100);
    floatBox3->set_VerticalAlignment(VerticalAlignment::Top);
    floatBox3->set_HorizontalAlignment(HorizontalAlignment::Right);
    floatBox3->get_Paragraphs()->Add(MakeObject<TextFragment>(String(u"FloatingBox_top")));
    floatBox3->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Blue()));
    page->get_Paragraphs()->Add(floatBox3);

    document->Save(outputFile);
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++でPDFにテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++のPDFテキストにツールチップを追加する](/pdf/ja/cpp/pdf-tooltip/)
- [TextをPDFからC++に置換](/pdf/ja/cpp/replace-text-in-pdf/)
- [C++でのテキストの回転PDF](/pdf/ja/cpp/rotate-text-inside-pdf/)
- [検索と抽出 PDF C++でのテキスト処理](/pdf/ja/cpp/search-and-get-text-from-pdf/)
- [C++におけるPDFテキストの](/pdf/ja/cpp/text-formatting-inside-pdf/)フォーマット

追加の型およびメンバーについては、[Aspose.PDF for C++ API reference](https://reference.aspose.com/pdf/cpp/). を参照してください。
