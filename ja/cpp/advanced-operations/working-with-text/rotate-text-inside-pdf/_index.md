---
title: "C++ における PDF テキストの回転"
linktitle: "テキストの回転"
type: docs
weight: 50
url: /ja/cpp/rotate-text-inside-pdf/
description: "C++ における TextBuilder を使用した PDF テキストの個別フラグメントおよび段落全体の回転、およびページ段落を用いた回転処理。"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ における PDF テキストフラグメントおよび段落の回転制御"
Abstract: "TextFragmentState および TextParagraph を使用した回転済み PDF テキストの作成。配置済みフラグメント、個別に回転された段落行、ページ段落フロー、および完全な多行段落の回転を比較します。"
---

テキスト状態を介してフラグメントに回転を適用する、または完全なTextParagraphを回転します。これらの例では、回転されたテキストを含む新しいドキュメントを生成します。入力されたPDF内の既存のテキストを回転させるものではありません。

## 開始する前に

Aspose.PDF for C++ を使用して C++ プロジェクトを設定し、利用可能な場合はライセンスを適用してください。以下のスニペットは、提供されたサンプルから独立した関数として再構成されたもので、サンプルプロジェクトのヘッダーおよび名前空間修飾子は削除されていますが、PDF 操作は保持されています。各関数で示されているヘッダーをインクルードし、アプリケーションからその関数を呼び出してください。必要に応じて、ヘルパー関数は同じブロック内に含まれています。

保存先の PDF パスを `outputFile` として渡します。大部分の関数は独自にテキストを作成するため `inputFile` を使用しません。ただし、テキスト、画像、フォントを読み込む例外的な関数については以下に説明します。各例で指定されたフォントがシステム上で利用可能であることを確認してください。

ここで主に使用されるAPIは[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)、[TextFragmentState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)、[TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)です。

## テキストフラグメントの回転

### TextBuilder を使用して配置された断片を回転させる

水平方向に異なる位置に3つの断片を作成する。最初の断片は回転させず、次の2つをそれぞれ45度および90度回転させた後、各断片を TextBuilder で追加する。

1. ページを作成し、3つのテキスト断片の位置とフォントを設定してください。
1. 最初の断片を回転させず、他の断片の回転角度を45度および90度に設定してください。
1. 各断片を [TextBuilder::AppendText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/appendtext/) で追加する。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->set_Position(MakeObject<Position>(100, 600));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->set_Position(MakeObject<Position>(200, 600));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(45);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->set_Position(MakeObject<Position>(300, 600));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(90);

    auto builder = MakeObject<TextBuilder>(page);
    builder->AppendText(textFragment1);
    builder->AppendText(textFragment2);
    builder->AppendText(textFragment3);

    document->Save(outputFile);
}
```

### 個々の段落行を回転する

3つのフラグメントを座標(200, 600)にある段落に追加します。最初のフラグメントを45度、3番目のフラグメントを-45度回転させ、中央のフラグメントは回転させません。

1. ページを作成し、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)を座標(200, 600)に配置します。
1. 最初のフラグメントを45度、3番目のフラグメントを-45度回転させ、中央のフラグメントは回転させません。
1. 3つのフラグメントを行として追加し、[TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/)を使用して段落を追加します。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Position(MakeObject<Position>(200, 600));

    auto textFragment1 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment1->get_TextState()->set_Rotation(45);

    auto textFragment2 = MakeObject<TextFragment>(String(u"main text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment3 = MakeObject<TextFragment>(String(u"another rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(-45);

    paragraph->AppendLine(textFragment1);
    paragraph->AppendLine(textFragment2);
    paragraph->AppendLine(textFragment3);

    auto textBuilder = MakeObject<TextBuilder>(page);
    textBuilder->AppendParagraph(paragraph);

    document->Save(outputFile);
}
```

### ページの段落フロー内でフラグメントを回転させる

3つのフラグメントをページの段落に直接追加します。最初のフラグメントは回転させず、残り2つにはそれぞれ315度および270度の回転を設定します。

1. [page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)を作成し、3つのテキストフラグメントにスタイルを適用してください。
1. 最初のフラグメントは回転させず、残りの回転を315度および270度に設定してください。
1. フラグメントをページの段落に直接追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RotateTextInsidePdf3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment1 = MakeObject<TextFragment>(String(u"main text"));
    textFragment1->get_TextState()->set_FontSize(12);
    textFragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));

    auto textFragment2 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment2->get_TextState()->set_FontSize(12);
    textFragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment2->get_TextState()->set_Rotation(315);

    auto textFragment3 = MakeObject<TextFragment>(String(u"rotated text"));
    textFragment3->get_TextState()->set_FontSize(12);
    textFragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    textFragment3->get_TextState()->set_Rotation(270);

    page->get_Paragraphs()->Add(textFragment1);
    page->get_Paragraphs()->Add(textFragment2);
    page->get_Paragraphs()->Add(textFragment3);

    document->Save(outputFile);
}
```

## 全ての段落を回転させる

### 複数行の段落を回転させる

添付のrotatedLineヘルパーを使用して、各段落に3本のスタイル付きの行を作成します。角度45度、135度、225度、315度で回転させた状態で、(200, 600)に4つの段落を描画します。

1. ページを作成し、`rotatedLine()` を使用してスタイル付きのテキストフラグメントを構築します。
1. (200, 600) に角度45度、135度、225度、315度で回転させた状態で4つの段落を作成してください。
1. 各段落に 3 行を追加し、[TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) を使用して段落を追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

static SharedPtr<TextFragment> rotatedLine(String text, bool underline)
{
    auto fragment = MakeObject<TextFragment>(text);
    fragment->get_TextState()->set_FontSize(12);
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    fragment->get_TextState()->set_BackgroundColor(Color::get_LightGray());
    fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
    fragment->get_TextState()->set_Underline(underline);
    return fragment;
}

void RotateTextInsidePdf4(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    for (int i = 0; i < 4; i++)
    {
        auto paragraph = MakeObject<TextParagraph>();
        paragraph->set_Position(MakeObject<Position>(200, 600));
        paragraph->set_Rotation(i * 90 + 45);

        auto textFragment1 = rotatedLine(String(u"Paragraph Text"), false);
        auto textFragment2 = rotatedLine(String(u"Second line of text"), false);
        auto textFragment3 = rotatedLine(String(u"And some more text..."), true);

        paragraph->AppendLine(textFragment1);
        paragraph->AppendLine(textFragment2);
        paragraph->AppendLine(textFragment3);

        auto builder = MakeObject<TextBuilder>(page);
        builder->AppendParagraph(paragraph);
    }

    document->Save(outputFile);
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++ で PDF にテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++ で PDF のテキストにツールチップを追加する](/pdf/ja/cpp/pdf-tooltip/)
- [C++ で FloatingBox を使用して PDF をレイアウトする](/pdf/ja/cpp/floating-box/)
- [PDF のテキストを C++ に置き換える](/pdf/ja/cpp/replace-text-in-pdf/)
- [C++ の PDF テキストを検索して抽出](/pdf/ja/cpp/search-and-get-text-from-pdf/)
- [C++ の PDF テキストをフォーマットする](/pdf/ja/cpp/text-formatting-inside-pdf/)

追加の型およびメンバーについては、[Aspose.PDF C++ APIリファレンス](https://reference.aspose.com/pdf/cpp/) を参照してください。
