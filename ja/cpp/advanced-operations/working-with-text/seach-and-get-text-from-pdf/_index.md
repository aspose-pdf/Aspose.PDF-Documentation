---
title: "C++ で PDF テキストを検索して抽出"
linktitle: "検索してテキストを取得"
type: docs
weight: 60
url: /ja/cpp/search-and-get-text-from-pdf/
description: "C++ で PDF テキストを検索・抽出し、断片のプロパティを検査し、正規表現を使用し、マッチ結果にリンクを追加"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ で PDF テキストを抽出し、検索結果を検査"
Abstract: "抽出された文字列に TextAbsorber を、テキスト断片およびそのプロパティに TextFragmentAbsorber を使用。ページフィルタおよびリージョンフィルタ、正規表現、複数パターン、スタイル検査、ハイパーリンク、ページ画像出力などの例を含む。"
---

テキスト文字列が必要な場合はTextAbsorberを、個別のマッチ、位置、フォントプロパティが必要な場合はTextFragmentAbsorberを使用します。これらの例は既存のPDFテキストを読み取りますが、スキャンされた画像に対してOCRを実行しません。これらのC++の例におけるページインデックスは1から始まります。

## 開始する前に

Aspose.PDF for C++ を使用して C++ プロジェクトを設定し、利用可能な場合はライセンスを適用してください。以下のスニペットは、提供されたサンプルから独立した関数として再構成されたもので、サンプルプロジェクトのヘッダーおよび名前空間修飾子は削除されていますが、PDF 操作は保持されています。各関数で示されているヘッダーをインクルードし、アプリケーションからその関数を呼び出してください。必要に応じて、ヘルパー関数は同じブロック内に含まれています。

既存のPDFのパスを`inputFile`として渡してください。ページ2にアクセスする例については、少なくとも2ページ必要です。コンソール専用の例では`outputFile`を使用しません。ハイパーリンクの例ではPDFを出力し、ページレンダリングの例ではPNGファイルを出力します。

ここでの主なAPIは[TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)、[TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/)、[TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/)、[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)です。

## テキストの抽出およびフラグメントの検査

### すべてのページの指定領域からテキストの抽出

プレーンテキスト抽出モードを使用し、検索矩形を(0, 0, 842, 250)として設定して各ページを走査します。抽出された文字列を出力します。コンソールラベルはありますが、これは抽出されたテキストの文字数（フラグメント数）ではありません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、[Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) 抽出モードで [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) を作成してください。
1. 抽出範囲を矩形(0, 0, 842, 250)に制限し、各ページを走査します。
1. 抽出されたテキストを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### 2ページ目の指定領域からテキストを抽出する  ZXERAB0018XZ 同じ抽出設定と矩形領域を使用しますが、2ページ目のみを対象とします。入力ドキュメントには少なくとも2ページ含まれている必要があります

同じ抽出設定と矩形を使用し、2 ページ目だけを処理してください。入力ドキュメントには少なくとも 2 ページが必要です。

1. PDF（少なくとも2ページを含むもの）を[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、[Pure](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/)モードで[TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/)を作成してください。
1. 抽出範囲を矩形（0, 0, 842, 250）に制限し、2ページ目に移動する。
1. 抽出されたテキストを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto textExtractionOptions =
        MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    auto textSearchOptions =
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true));
    auto absorber = MakeObject<TextAbsorber>(textExtractionOptions, textSearchOptions);

    document->get_Pages()->idx_get(2)->Accept(absorber);
    std::cout << (String(u"Text fragments found: ") + absorber->get_Text()) << std::endl;
}
```

### テキスト断片のプロパティを確認する

すべてのページを巡回し、各断片のテキスト、位置、XインデントおよびYインデント、フォント名、フォントのアクセシビリティおよび埋め込みフラグ、サブセットの有無、サイズ、前景色を出力する。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を使用してすべてのページを閲覧する。
1. 各フラグメントのテキスト、位置、フォント名およびフラグ、フォントサイズ、および前景色を読み取ってください。
1. 収集したプロパティを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(absorber);

	for (auto& fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        std::cout << (String(u"XIndent: ") + fragment->get_Position()->get_XIndent()) << std::endl;
        std::cout << (String(u"YIndent: ") + fragment->get_Position()->get_YIndent()) << std::endl;
        std::cout << (String(u"Font - Name: ") + fragment->get_TextState()->get_Font()->get_FontName())
                  << std::endl;
        std::cout << (String(u"Font - IsAccessible: ") +
                      fragment->get_TextState()->get_Font()->get_IsAccessible())
                  << std::endl;
        std::cout << (String(u"Font - IsEmbedded: ") +
                      fragment->get_TextState()->get_Font()->get_IsEmbedded())
                  << std::endl;
        std::cout << (String(u"Font - IsSubset: ") +
                      fragment->get_TextState()->get_Font()->get_IsSubset())
                  << std::endl;
        std::cout << (String(u"Font Size: ") + fragment->get_TextState()->get_FontSize()) << std::endl;
        std::cout << (String(u"Foreground Color: ") + fragment->get_TextState()->get_ForegroundColor())
                  << std::endl;
    }
}
```

### 2ページ目にフレーズを検索する

2ページ目で「whale」を検索し、各検索結果のテキストおよび位置を出力する。

1. 少なくとも2ページを含む PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、`whale` 用の [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成してください。
1. ページ2に移動し、各一致箇所のテキストと位置を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale"));
    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 吸収装置を複数回の訪問で再利用する

ページ1で「whale」を検索し、累積結果を出力してください。その後、ページ2および同じ吸収装置を使ってドキュメント全体を検索し、再度出力してください。繰り返しの訪問により、一致箇所が重複して蓄積されることがあります。これは、ページ単位で重複除去されたレポートではありません。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、吸収装置の検索語句を`whale`に設定してください。
1. ページ1に移動し、その一致結果を出力してください。
1. 同じ吸収装置を再利用してページ2に移動し、その後ドキュメント全体を検索してください。
1. 重複を含む蓄積された一致を印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSequentialSearch(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_Phrase(String(u"whale"));

    document->get_Pages()->idx_get(1)->Accept(absorber);
    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }

    std::cout << (String(u"--")) << std::endl;

    document->get_Pages()->idx_get(2)->Accept(absorber);
    absorber->Visit(document);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Page: ") + fragment->get_Page()->get_Number()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

## 検索文字列とパターン

### ページの特定領域内で文字列を検索する

ページ2の(0, 0, 842, 250)区域内で「elephant」を検索し、各一致箇所とその位置を出力する。

1. PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開き、`elephant`用に[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/)を(0, 0, 842, 250)区域内に設定してください。
1. ページ2を表示し、各一致箇所とその位置を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchPhrase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        String(u"elephant"),
        MakeObject<TextSearchOptions>(MakeObject<Aspose::Pdf::Rectangle>(0, 0, 842, 250, true)));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 正規表現による検索

「検索ページ 2」で、正規表現検索を有効にして、パターン \d+\.\d+ を使用して10進数を検索します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、[TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) をdecimal-numberパターン `\d+\.\d+` と正規表現検索を設定してください。
1. ページ2を表示し、各一致箇所とその位置を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchRegex(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(
        MakeObject<System::Text::RegularExpressions::Regex>(String(u"\\d+\\.\\d+")),
        MakeObject<TextSearchOptions>(true));

    document->get_Pages()->idx_get(2)->Accept(absorber);

    for (auto fragment : absorber->get_TextFragments())
    {
        std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
        std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
    }
}
```

### 複数のパターンを検索

別々のクジラ用およびゾウ用の正規表現を使用してすべてのページを検索します。RegexResults から各パターンの結果コレクションを読み取り、フラグメントのテキストと位置を出力します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、`whale` および `elephant` 用の個別の正規表現を持つ吸収子（ absorber ）を作成してください。
1. すべてのページを訪問し、[RegexResults](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) から各パターンの一致箇所を取得してください。
1. 各一致箇所のテキストと位置を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/array.h>
#include <system/collections/dictionary.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchListOfPhrases(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto patterns = MakeArray<SharedPtr<System::Text::RegularExpressions::Regex>>(
        {MakeObject<System::Text::RegularExpressions::Regex>(String(u"whale")),
         MakeObject<System::Text::RegularExpressions::Regex>(String(u"elephant"))});
    auto absorber = MakeObject<TextFragmentAbsorber>(patterns, MakeObject<TextSearchOptions>(true));
    document->get_Pages()->Accept(absorber);

    for (auto fragments : absorber->get_RegexResults()->get_Values())
    {
        for (auto fragment : fragments)
        {
            std::cout << (String(u"Text: ") + fragment->get_Text()) << std::endl;
            std::cout << (String(u"Position: ") + fragment->get_Position()) << std::endl;
        }
    }
}
```

## 検索結果を使用・検証します

### 一致した単語をハイパーリンクに変換します

1ページ目で「whale」または「elephant」を検索し、各一致箇所を青色で下線付きにスタイル設定し、一致した単語に基づいて Wikipedia の WebHyperlink を割り当てます。修正された PDF を保存します。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、正規表現を使用してページ 1 を `whale` または `elephant` 検索します。
1. 各一致する部分を青色で装飾し、下線を引きます。
1. 一致する単語に対応するWikipedia記事に[WebHyperlink](https://reference.aspose.com/pdf/cpp/aspose.pdf/webhyperlink/)を割り当てます。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/WebHyperlink.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchAndAddHyperlink(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>(String(u"whale|elephant"));
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        fragment->get_TextState()->set_ForegroundColor(Color::get_Blue());
        fragment->get_TextState()->set_Underline(true);
        fragment->set_Hyperlink(
            MakeObject<WebHyperlink>(String(u"https://en.wikipedia.org/wiki/") + fragment->get_Text()));
    }

    document->Save(outputFile);
}
```

### 太字および不可視の部分を検証します

ページ1を表示し、FontStyleがBoldに等しい部分、およびInvisibleが有効な部分を出力します。この等価チェックでは、太字フラグを含むあらゆる組み合わせではなく、正確なBold値を対象とします。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、1ページ目からテキスト断片を収集します。
1. フォントスタイルが `Bold` に等しい断片のテキストを印刷してください。
1. [Invisible](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/) フラグを独立してチェックし、非表示としてマークされた断片のテキストを印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void TextFragmentAbsorberSearchStyledText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextFragmentAbsorber>();
    absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));
    absorber->Visit(document->get_Pages()->idx_get(1));

    for (auto fragment : absorber->get_TextFragments())
    {
        if (fragment->get_TextState()->get_FontStyle() == FontStyles::Bold)
        {
            std::cout << (String(u"Bold: ") + fragment->get_Text()) << std::endl;
        }
        if (fragment->get_TextState()->get_Invisible())
        {
            std::cout << (String(u"Invisible: ") + fragment->get_Text()) << std::endl;
        }
    }
}
```

### ページをレンダリングし、テキスト座標をレポートします

各ページで空白以外の文字列を検索し、各ページを150 DPIでPNGにレンダリングして、断片とページの上Y座標を印刷します。出力ファイル名が .png で終わる場合、ページ番号が出力ファイル名に挿入されます。本実装ではハイライト注釈を描画せず、ハイライトされた PDF を保存しません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開き、正規表現アブソーバーを設定して空白以外の文字列にマッチさせます。
1. 各ページを訪問し、[PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/) を使用して 150 DPI の番号付き PNG にレンダリングします。
1. 各マッチしたフラグメントの上端 Y 座標を、ページの上端 Y 座標とともに出力してください。

```cpp
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <system/text/regularexpressions/regex.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
using namespace Aspose::Pdf::Devices;

void TextFragmentAbsorberSearchAndHighlight(String inputFile, String outputFile)
{
    int resolution = 150;
    auto pngDevice = MakeObject<PngDevice>(MakeObject<Resolution>(resolution, resolution));

    {
        auto document = MakeObject<Document>(inputFile);
        auto absorber = MakeObject<TextFragmentAbsorber>(
            MakeObject<System::Text::RegularExpressions::Regex>(String(u"[\\S]+")));
        absorber->set_TextSearchOptions(MakeObject<TextSearchOptions>(true));

        for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); pageNumber++)
        {
            auto page = document->get_Pages()->idx_get(pageNumber);
            page->Accept(absorber);

            {
                auto stream = MakeObject<System::IO::MemoryStream>();
                pngDevice->Process(page, stream);
                auto output = outputFile.Replace(u".png", String::Format(u"_{0}.png", page->get_Number()));
                System::IO::File::WriteAllBytes(output, stream->ToArray());
            }

            for (auto textFragment : absorber->get_TextFragments())
            {
                auto pageRect = page->GetPageRect(true);
                std::cout << (String(u"TextFragment = ") + textFragment->get_Text() +
                              String(u" Page URY = ") + pageRect->get_URY() +
                              String(u" TextFragment URY = ") + textFragment->get_Rectangle()->get_URY())
                          << std::endl;
            }
        }
    }
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++ で PDF にテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++ で PDF のテキストにツールチップを追加する](/pdf/ja/cpp/pdf-tooltip/)
- [C++ で FloatingBox を使用して PDF をレイアウトする](/pdf/ja/cpp/floating-box/)
- [PDF のテキストを C++ に置き換える](/pdf/ja/cpp/replace-text-in-pdf/)
- [C++ の PDF テキストを回転](/pdf/ja/cpp/rotate-text-inside-pdf/)
- [C++ の PDF テキストをフォーマットする](/pdf/ja/cpp/text-formatting-inside-pdf/)

追加の型およびメンバーについては、[Aspose.PDF C++ APIリファレンス](https://reference.aspose.com/pdf/cpp/) を参照してください。
