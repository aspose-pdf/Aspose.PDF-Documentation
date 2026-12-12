---
title: "PDFのテキストをC++で置換"
linktitle: "テキストを置換"
type: docs
weight: 40
url: /ja/cpp/replace-text-in-pdf/
description: "PDFのテキストとフォントを置換し、置換後のレイアウトを調整し、C++を使用してドキュメント、ページ、または領域からテキストを削除する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++でPDFのテキストを検索・置換・リサイズ・削除する"
Abstract: "TextFragmentAbsorberとTextReplaceOptionsを使用して既存のPDFコンテンツを変更する。本サンプルでは、ドキュメント全体および領域単位での置換、フォント変更、置換後の適合調整、可視または不可視テキストの削除をカバーする。"
---

TextFragmentAbsorber を使用して既存の PDF テキストを検索し、一致する断片を更新します。新しいテキストを異なる長方形領域に合わせる必要がある場合は、置換オプションを設定してください。以下の例は、スキャン画像内に埋め込まれたテキストではなく、テキスト コンテンツに対して操作を行います。

## 開始する前に

Aspose.PDF for C++ を使用して C++ プロジェクトを設定し、利用可能な場合はライセンスを適用してください。以下のスニペットは、提供されたサンプルから独立した関数として再構成されたもので、サンプルプロジェクトのヘッダーおよび名前空間修飾子は削除されていますが、PDF 操作は保持されています。各関数で示されているヘッダーをインクルードし、アプリケーションからその関数を呼び出してください。必要に応じて、ヘルパー関数は同じブロック内に含まれています。

既存の PDF のパスを `inputFile` として渡します。2ページ目にアクセスする例は、少なくとも2ページが必要です。出力先の PDF パスを `outputFile` として渡します。

ここでの主なAPIは[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)、[TextReplaceOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)、[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)、[TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/)、[FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/)です。

## テキストの置換

### 全ページのテキストの置換

全ページを検索して、文字列PDFを検索し、各一致箇所を「pdf」に置換して、変更されたドキュメントを保存する。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、文字列`PDF`用の[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)を作成してください。
1. 全ページを巡回し、各一致箇所のテキストを`pdf`に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextOnAllPages(String inputFile, String outputFile)
{
    String searchPhrase = String(u"PDF");
    String replacePhrase = String(u"pdf");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        document->get_Pages()->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### ページの領域内のテキストを置換する  ZXERAB0018XZ 1ページのみにおいて、ドキュメントの検索範囲を矩形（300, 442, 500, 742）に限定し、一致する箇所をDOCに置換してください

ページ1のみに対し、ドキュメントの検索範囲を矩形領域（300, 442, 500, 742）に限定し、一致する部分を「DOC」で置換します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、`doc` のための [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成してください。
1. [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) を使用して、1 ページの (300, 442, 500, 742) に検索範囲を制限します。
1. 各一致するフラグメントのテキストを `DOC` に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextInParticularPageRegion(String inputFile, String outputFile)
{
    String searchPhrase = String(u"doc");
    String replacePhrase = String(u"DOC");

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(searchPhrase);
        absorber->get_TextSearchOptions()->set_LimitToPageBounds(true);
        absorber->get_TextSearchOptions()->set_Rectangle(
            MakeObject<Aspose::Pdf::Rectangle>(300, 442, 500, 742, true));
        document->get_Pages()->idx_get(1)->Accept(absorber);

        for (auto fragment : absorber->get_TextFragments())
        {
            fragment->set_Text(replacePhrase);
        }

        document->Save(outputFile);
    }
}
```

### フォントサイズを設定せずに置換幅を調整します

1ページ目の最初のフラグメントを取り、左側の矩形境界線を50ポイント内側に移動し、右側の境界線も同様に50ポイント内側に移動した後、そのテキストを複製します。この例ではAdjustSpaceWidthを使用しており、フォントサイズを明示的に変更していません。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)を使用して1ページ目の最初のテキストフラグメントを取得してください。
1. その矩形の左右の水平境界線をいずれも50ポイント内側に移動してください。
1. 置換オプションに矩形および[AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)を設定し、フラグメントのテキストを2つのコピーで置換してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftWithoutChangingFontSize(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto rectangle = fragment->get_Rectangle();
    rectangle->set_LLX(rectangle->get_LLX() + 50);
    rectangle->set_URX(rectangle->get_URX() - 50);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### ページ単位の置換矩形の使用

ページ1の最初のフラグメントを取り、ページのMediaBoxから、左、右、および上部にそれぞれ20ポイントの余白を持つ置換用矩形を導出してください。フラグメントのテキストを複製し、AdjustSpaceWidthを使用してください。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ1の最初のテキストフラグメントを選択してください。
1. ページ[MediaBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)から、左、右、および上部にそれぞれ20ポイントの余白を持つ矩形を構築してください。
1. 置換オプションに矩形と[AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/)を設定し、その後フラグメントのテキストを2倍にしてください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndShiftParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    auto mediaBox = document->get_Pages()->idx_get(1)->get_MediaBox();
    auto rectangle = MakeObject<Aspose::Pdf::Rectangle>(
        mediaBox->get_LLX() + 20, mediaBox->get_LLY(),
        mediaBox->get_URX() - 20, mediaBox->get_URY() - 20);
    fragment->get_ReplaceOptions()->set_Rectangle(rectangle);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 置換テキストをスケーリングして矩形全体を埋めるようにしてください

1ページ目の最初の断片を取得し、置換矩形を (100, 300, 512, 692) に設定し、テキストを複製します。ScaleToFill と AdjustSpaceWidth を併用してください。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ1の最初のテキストフラグメントを選択してください。
1. 置換範囲を (100, 300, 512, 692) に設定し、[AdjustSpaceWidth](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) と `ScaleToFill` を選択してください。
1. フラグメントのテキストを、それ自身の2つのコピーで置換してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndResizeAndExpandFont(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(
        MakeObject<Aspose::Pdf::Rectangle>(100, 300, 512, 692, true));
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ScaleToFill);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### 置換テキストを収めるために縮小します

ページ1の最初のフラグメントを取り、その元の矩形を置換範囲として保持します。そのテキストを複製し、ShrinkToFit と AdjustSpaceWidth を組み合わせます。各「最初のフラグメント」の例は、ページにテキストフラグメントが存在しない場合に例外をスローします。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、ページ1の最初のテキストフラグメントを選択してください。
1. フラグメントの元の矩形を置換範囲として使用し、[ShrinkToFit](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textreplaceoptions/) および `AdjustSpaceWidth` を選択してください。
1. フラグメントのテキストを、それ自身の2つのコピーで置換してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <stdexcept>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextAndFitTextIntoRectangle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->Visit(document->get_Pages()->idx_get(1));

    if (absorber->get_TextFragments()->get_Count() == 0)
        throw std::runtime_error("No matching text fragments found");
    auto fragment = absorber->get_TextFragments()->idx_get(1);
    String text = fragment->get_Text();
    fragment->get_ReplaceOptions()->set_Rectangle(fragment->get_Rectangle());
    fragment->get_ReplaceOptions()->set_FontSizeAdjustmentAction(
        TextReplaceOptions::FontSizeAdjustment::ShrinkToFit);
    fragment->get_ReplaceOptions()->set_ReplaceAdjustmentAction(
        TextReplaceOptions::ReplaceAdjustment::AdjustSpaceWidth);
    fragment->set_Text(text + String(u" ") + text);

    document->Save(outputFile);
}
```

### プレースホルダーを置換し、そのスタイルの設定

すべてのページを検索し、リテラル プレースホルダー [Long_placeholder_Long_placeholder] を「John Smith, South Development Studio」で置換してください。フォントをCalibri、サイズを12ポイント、文字色をナビーブルーに設定してください。提供された実装では、段落の再フローまたは置換調整を明示的に設定しません。

1. PDF を[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、すべてのページを検索してリテラル プレースホルダー `[Long_placeholder_Long_placeholder]` を探してください。
1. 各一致個所を「John Smith, South Development Studio」で置換してください。
1. 置換後のテキストを12ポイントのCalibri、ナビーブルーの文字色に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AutomaticallyRearrangePageContents(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"[Long_placeholder_Long_placeholder]"));
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->set_Text(String(u"John Smith, South Development Studio"));
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Calibri")));
        textFragment->get_TextState()->set_FontSize(12);
        textFragment->get_TextState()->set_ForegroundColor(Color::get_Navy());
    }

    document->Save(outputFile);
}
```

### 正規表現の一致個所を置換してください。  ZXERAB0054XZ ページ1で、4桁、ハイフン、4桁に一致する値を探します。それらをABC1-2XZYに置き換え、フォントをVerdana、文字色を青、背景色を薄い緑に設定します

ページ1で、4桁の数字、ハイフン、4桁の数字に一致する値を検索し、それらを「ABC1-2XZY」に置換して、フォントをVerdana、文字色を青、背景色を明るい緑に適用します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、4桁の数字、ハイフン、その後に4桁の数字が続くパターンを正規表現で検索できるようにします。
1. 1ページ目に移動し、各一致箇所を `ABC1-2XZY` で置換してください。
1. 各置換結果に対して、フォントに Verdana を適用し、前景を青、背景を薄い緑に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceTextBasedOnRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d{4}-\\d{4}")));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    document->get_Pages()->idx_get(1)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->set_Text(String(u"ABC1-2XZY"));
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        fragment->get_TextState()->set_FontSize(12);
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_BackgroundColor(Color::get_LightGreen());
    }

    document->Save(outputFile);
}
```

## フォントを置換し、使用されていないフォントの削除

### 特定のフォントの置換

すべてのページを検索し、フォント名が Arial-BoldMT である箇所のみ Verdana に変更します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、すべてのページからテキストフラグメントを収集します。
1. 各フラグメントのフォント名を確認し、`Arial-BoldMT` を使用しているフラグメントに Verdana を割り当てます。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ReplaceFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        if (String(u"Arial-BoldMT") == fragment->get_TextState()->get_Font()->get_FontName())
        {
            fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Verdana")));
        }
    }

    document->Save(outputFile);
}
```

### フォントの置換および未使用リソースの削除

RemoveUnusedFonts を設定した TextEditOptions を作成し、すべてのページを巡回して、検出されたすべてのフリーガメントのフォントを「Times New Roman」に変更します。この例ではフォントの置換も行います；これは単なるリソースのクリーンアップ処理ではありません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、[TextEditOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/texteditoptions/) を使用して [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成し、未使用フォントを削除するように設定してください。
1. すべてのページを巡回し、収集された各フリーガメントのフォントを「Times New Roman」に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextEditOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveUnusedFonts(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto options = MakeObject<TextEditOptions>(TextEditOptions::FontReplace::RemoveUnusedFonts);
    auto absorber = MakeObject<TextFragmentAbsorber>(options);
    document->get_Pages()->Accept(absorber);

    for (auto textFragment : absorber->get_TextFragments())
    {
        textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    }

    document->Save(outputFile);
}
```

## テキストを削除

### 文書からテキストを削除  ZXERAB0072XZ：RemoveAllTextを呼び出して、ドキュメント内のすべてのページからテキストコンテンツを削除し、その後結果の保存

ドキュメントに対してRemoveAllTextを呼び出して、すべてのページのテキストコンテンツを削除した上で、結果を保存します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. ドキュメントを [RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/) に渡して、すべてのページからテキストを削除してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber1(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document);
    document->Save(outputFile);
}
```

### 1ページからテキストの削除

ページ1のみに対して RemoveAllText を呼び出します。他のページは削除メソッドに渡されません。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、1ページ目を取得してください。
1. そのページを[RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/)に渡してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber2(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1));
    document->Save(outputFile);
}
```

### ページの領域からテキストの削除

1ページ目における矩形領域(10, 200, 120, 600)からテキストを削除します。この例では、ページ全体のコンテンツを削除したり、他のページを処理したりすることはありません。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、1ページ目を取得してください。
1. パスページ1と矩形（10, 200, 120, 600）を[RemoveAllText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/removealltext/)に渡してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveAllTextUsingAbsorber3(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->RemoveAllText(document->get_Pages()->idx_get(1),
                            MakeObject<Aspose::Pdf::Rectangle>(10, 200, 120, 600, true));
    document->Save(outputFile);
}
```

### 不可視のテキストフラグメントを削除

すべてのページを訪問し、置換調整を「なし（None）」に設定します。テキストフラグメントのTextState::Invisibleフラグがtrueの場合にのみ、そのフラグメントのテキストをString::Emptyに設定します。これは、可能なすべての形式の非表示コンテンツを対象とするものではありません。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、置換調整を`None`に設定した[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)を構成してください。
1. すべてのページを訪問し、各フラグメントの[Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)フラグを確認してください。
1. 画面表示されていない部分（fragment）のテキストを `String::Empty` に設定してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextReplaceOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void RemoveHiddenText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextFragmentAbsorber>();
    textAbsorber->set_TextReplaceOptions(
        MakeObject<TextReplaceOptions>(TextReplaceOptions::ReplaceAdjustment::None));
    document->get_Pages()->Accept(textAbsorber);

    for (auto &fragment : textAbsorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_Invisible())
        {
            fragment->set_Text(String::Empty);
        }
    }

    document->Save(outputFile);
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++ で PDF にテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++ で PDF のテキストにツールチップを追加する](/pdf/ja/cpp/pdf-tooltip/)
- [C++ で FloatingBox を使用して PDF をレイアウトする](/pdf/ja/cpp/floating-box/)
- [C++ の PDF テキストを回転](/pdf/ja/cpp/rotate-text-inside-pdf/)
- [C++ の PDF テキストを検索して抽出](/pdf/ja/cpp/search-and-get-text-from-pdf/)
- [C++ の PDF テキストをフォーマットする](/pdf/ja/cpp/text-formatting-inside-pdf/)

追加の型およびメンバーについては、[Aspose.PDF C++ APIリファレンス](https://reference.aspose.com/pdf/cpp/) を参照してください。
