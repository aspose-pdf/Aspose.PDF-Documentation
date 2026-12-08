---
title: "形式 PDFテキスト（C++）"
linktitle: "テキストの書式設定"
type: docs
weight: 70
url: /ja/cpp/text-formatting-inside-pdf/
description: "制御：PDFのテキスト間隔を調整し、リストを作成し、脚注と末注を追加し、ページレイアウトとタブをC++で設定します。"
lastmod: "2026-12-08"
sitemap:
    changefreq: monthly
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++でPDFの間隔、リスト、注釈、ページレイアウトを書式設定"
Abstract: "TextState、TextParagraph、および関連するレイアウトAPIを使用してテキストを書式設定します。各例では、行と文字の間隔、テキストおよびマークアップリスト、脚注と末注、インラインコンテンツ、列、およびカスタムタブストップを示しています。"
---

Aspose.PDF for C++ を使用してテキストの間隔を制御し、構造化されたページコンテンツを作成します。これらの例では、リスト、メモ、レイアウト設定を含む新規ドキュメントを作成します。フォントの装飾、色、罫線については、テキスト挿入ガイドを参照してください。

## 開始する前に

Aspose.PDF for C++ を使用して C++ プロジェクトを設定し、利用可能な場合はライセンスを適用してください。以下のスニペットは、提供されたサンプルから独立した関数として再構成されたもので、サンプルプロジェクトのヘッダーおよび名前空間修飾子は削除されていますが、PDF 操作は保持されています。各関数で示されているヘッダーをインクルードし、アプリケーションからその関数を呼び出してください。必要に応じて、ヘルパー関数は同じブロック内に含まれています。

保存先の PDF パスを `outputFile` として渡します。大部分の関数は独自にテキストを作成するため `inputFile` を使用しません。ただし、テキスト、画像、フォントを読み込む例外的な関数については以下に説明します。各例で指定されたフォントがシステム上で利用可能であることを確認してください。

ここでは主に、[TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)、[TextFormattingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/)、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/)、[Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)、[FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)、[TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/) という主な API を使用します。

## 行間および文字間隔

### 行間隔を設定

入力ディレクトリからlorem.txtを読み込み、存在しない場合はフォールバックテキストを使用します。フライグメントに12ポイントのフォントサイズと行間隔16を設定します。

1. ページを作成し、`lorem.txt`を読み込むか、フォールバックテキストを使用してください。
1. フライグメントのフォントサイズを12ポイントに設定し、[LineSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentstate/)を16に設定してください。
1. フラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSimpleCase(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto loremPath = System::IO::Path::Combine(inputFile, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    auto textFragment = MakeObject<TextFragment>(text);
    textFragment->get_TextState()->set_FontSize(12);
    textFragment->get_TextState()->set_LineSpacing(16);
    page->get_Paragraphs()->Add(textFragment);

    document->Save(outputFile);
}
```

### フォントに基づく行間モードの比較

入力ディレクトリから HPSimplified.ttf および lorem.txt を読み込みます。2つのフラグメントに対して、フォントサイズとフルサイズの行間モードを使用します。lorem.txt にはフォールバックテキストが設定されていますが、フォントファイルは必須です。

1. ページを作成し、`HPSimplified.ttf` を開いて `lorem.txt` を読み込むか、またはフォールバックテキストを使用してください。
1. 読み込んだフォントを使用して2つのフラグメントを作成し、1つを `FontSize` モード、もう1つを [FullSize](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textformattingoptions/) モードで設定してください。
1. 両方のフラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontTypes.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <system/io/file_stream.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SpecifyLineSpacingSpecificCase(String inputDir, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fontFile = System::IO::Path::Combine(inputDir, String(u"HPSimplified.ttf"));
    auto loremPath = System::IO::Path::Combine(inputDir, String(u"lorem.txt"));
    String text = System::IO::File::Exists(loremPath) ? System::IO::File::ReadAllText(loremPath)
                                                      : String(u"Lorem ipsum text not found.");

    {
        auto fontStream = System::IO::File::OpenRead(fontFile);
        auto font = FontRepository::OpenFont(fontStream, FontTypes::TTF);

        auto fragment1 = MakeObject<TextFragment>(text);
        fragment1->get_TextState()->set_Font(font);
        fragment1->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment1->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FontSize);
        page->get_Paragraphs()->Add(fragment1);

        auto fragment2 = MakeObject<TextFragment>(text);
        fragment2->get_TextState()->set_Font(font);
        fragment2->get_TextState()->set_FormattingOptions(MakeObject<TextFormattingOptions>());
        fragment2->get_TextState()->get_FormattingOptions()->set_LineSpacing(
            TextFormattingOptions::LineSpacingMode::FullSize);
        page->get_Paragraphs()->Add(fragment2);
    }

    document->Save(outputFile);
}
```

### フラグメントに文字間隔の設定

添付の makeCharacterSpacingFragment ヘルパーを使用して、文字間隔がそれぞれ 2.0、1.0、および 0.75 ポイントの3つのフラグメントを追加する。

1. ページを1つ持つ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成してください。
1. `makeCharacterSpacingFragment()` を使用して、間隔がそれぞれ 2.0、1.0、および 0.75 ポイントの3つのフラグメントを作成してください。
1. すべての3つのフラグメントをページの段落に追加してください。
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

static SharedPtr<TextFragment> makeCharacterSpacingFragment(float spacing)
{
    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(spacing);
    return fragment;
}

void CharacterSpacingUsingTextFragment(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(2.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(1.0f));
    page->get_Paragraphs()->Add(makeCharacterSpacingFragment(0.75f));

    document->Save(outputFile);
}
```

### 段落内での文字間隔の設定

文字断片に対して2ポイントの文字間隔値を適用し、単語折り返しされた段落矩形に追加した後、TextBuilder を使用して描画する。

1. ページを作成し、[TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) を使用して単語折り返しされた段落矩形を設定してください。
1. 文字断片に対して [CharacterSpacing](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/set_characterspacing/) を2ポイントに設定し、それを段落に1行として追加してください。
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) を使用して段落を追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CharacterSpacingUsingTextParagraph(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(100, 700, 500, 750, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    auto fragment = MakeObject<TextFragment>(String(u"Sample Text with character spacing"));
    fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment->get_TextState()->set_FontSize(14);
    fragment->get_TextState()->set_CharacterSpacing(2.0f);

    paragraph->AppendLine(fragment);
    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

## リストの作成

### 番号付きのテキストリストの作成

四つのテキスト項目の先頭に1から始まる番号を付加し、それをワードラップされたTextParagraphの行として追加します。リストマーカーは、意味的にタグ付けされたリスト要素ではなく、テキストとします。

1. ページを作成し、語末改行される [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) を設定してください。
1. 四つの項目それぞれの先頭に1から始まる番号を付加し、それを個別の行として追加します。
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) を使用して段落を追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (int i = 0; i < items->get_Length(); i++)
    {
        auto fragment =
            MakeObject<TextFragment>(String::Format(u"{0}", i + 1) + String(u". ") + items[i]);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 箇条書きのテキストリストの作成

4つの項目の前にハイフンを付加し、それを語末改行される TextParagraph に追加する。マーカーはリテラルテキストである。

1. ページを作成し、語末改行される [TextParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textparagraph/) を設定してください。
1. 4つの項目それぞれの前にハイフンを付加し、別々の行として追加する。
1. [TextBuilder](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textbuilder/) を使用して段落を追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextFormattingOptions.h>
#include <Aspose.PDF.Cpp/Text/TextParagraph.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletList(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto items =
        MakeArray<String>({String(u"First item in the list"),
                           String(u"Second item with more text to demonstrate wrapping behavior."),
                           String(u"Third item"), String(u"Fourth item")});

    auto builder = MakeObject<TextBuilder>(page);
    auto paragraph = MakeObject<TextParagraph>();
    paragraph->set_Rectangle(MakeObject<Aspose::Pdf::Rectangle>(80, 200, 400, 800, true));
    paragraph->get_FormattingOptions()->set_WrapMode(TextFormattingOptions::WordWrapMode::ByWords);

    for (auto item : items)
    {
        auto fragment = MakeObject<TextFragment>(String(u"- ") + item);
        fragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
        fragment->get_TextState()->set_FontSize(12);
        paragraph->AppendLine(fragment);
    }

    builder->AppendParagraph(paragraph);
    document->Save(outputFile);
}
```

### 番号付きの HTML リストの作成

HtmlFragment を使用して、4つの項目を含む順序付きリストをレンダリングする。

1. ページを作成し、4つの項目を持つ順序付きリストを含む [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) を構築する。
1. フラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <system/string.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;
void CreateNumberedListHtmlVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String htmlList = String(u"<ol><li>First item in the list</li>") +
                      String(u"<li>Second item with more text to demonstrate wrapping behavior.</li>") +
                      String(u"<li>Third item</li><li>Fourth item</li></ol>");
    page->get_Paragraphs()->Add(MakeObject<HtmlFragment>(htmlList));
    document->Save(outputFile);
}
```

### LaTeX の箇条書きの作成

LaTeXのitemize環境で4つの項目をTeXFragmentとして描画する。

1. ページを作成し、[TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)を`itemize`環境で4つの項目とともに構築する。
1. フラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateBulletListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{itemize}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{itemize}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

### 番号付きのLaTeXリストの作成

LaTeXのenumerate環境で4つの項目をTeXFragmentとして描画する。

1. ページを作成し、[TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/)を`enumerate`環境で4つの項目とともに構築する。
1. フラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNumberedListLatexVersion(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    String texList =
        String(u"Lists are easy to create: \\begin{enumerate}") + String(u"\\item First item") +
        String(u"\\item Second item with more text to demonstrate wrapping behavior.") +
        String(u"\\item Third item") + String(u"\\item Fourth item") + String(u"\\end{enumerate}");
    page->get_Paragraphs()->Add(MakeObject<TeXFragment>(texList));
    document->Save(outputFile);
}
```

## 脚注と末脚注

### 脚注の追加

フットノートを通じてTextFragmentにメモを添付し、IsInLineParagraphを有効化した状態でもう1つのフラグメントを追加します。

1. ページを作成し、[FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を通じてテキストフラグメントに[Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)を添付してください。
1. フラグメントをページに追加した後、[IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/)を有効化した状態で継続フラグメントを追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    page->get_Paragraphs()->Add(textFragment);

    auto inlineText =
        MakeObject<TextFragment>(String(u" This is another text after footnote in the same paragraph."));
    inlineText->set_IsInLineParagraph(true);
    inlineText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    inlineText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(inlineText);

    document->Save(outputFile);
}
```

### フットノートのスタイル設定

メインフラグメントに添付する前に、メモに固有のTextState（フォント：Times New Roman、サイズ：10ポイント、前景色：赤、スタイル：斜体）を付与します。  ZXERAB0072XZ メインテキスト用のページとテキストフラグメントを作成します。

1. ページを作成し、本文用のテキストフラグメントを作成してください。
1. ノートの[TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)を10ポイントのTimes New Romanに設定し、赤色の斜体テキストとします。
1. ノートに[FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を割り当て、フラグメントをページに追加します。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteCustomTextStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);

    auto note = MakeObject<Note>(String(u"This is the footnote content with custom text style."));
    auto noteTextState = MakeObject<TextState>();
    noteTextState->set_Font(FontRepository::FindFont(String(u"Times New Roman")));
    noteTextState->set_FontSize(10);
    noteTextState->set_ForegroundColor(Color::get_Red());
    noteTextState->set_FontStyle(FontStyles::Italic);
    note->set_TextState(noteTextState);
    textFragment->set_FootNote(note);

    page->get_Paragraphs()->Add(textFragment);
    document->Save(outputFile);
}
```

### カスタム脚注マーカーを設定

脚注を作成し、そのテキストマーカーを3つのアスタリスクに設定します。

1. ページを作成し、[FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を通じて主なフラグメントに [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) を添付してください。
1. メモの`Text`マーカーを3つのアスタリスクに設定し、テキストフラグメントをページに追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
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

void AddFootnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_FootNote(MakeObject<Note>(String(u"This is the footnote content.")));
    textFragment->get_FootNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    auto anotherText = MakeObject<TextFragment>(String(u" This is another text without footnote."));
    anotherText->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    anotherText->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(anotherText);

    document->Save(outputFile);
}
```

### 脚注の区切り線をスタイル設定します

ページのNoteLineStyleに、赤色で2ポイントの破線を持つGraphInfoを設定し、その後、脚注付きの2つのフラグメントを追加します。

1. ページを作成し、赤色で2ポイントの破線の[GraphInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/graphinfo/)を設定してください。
1. 行設定をページの[NoteLineStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/)に割り当てます。
1. ページに脚注付きの2つのテキスト断片を追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/GraphInfo.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <system/array.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithCustomLineStyle(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto graphInfo = MakeObject<GraphInfo>();
    graphInfo->set_LineWidth(2);
    graphInfo->set_Color(Color::get_Red());
    graphInfo->set_DashArray(MakeArray<int>({3}));
    graphInfo->set_DashPhase(1);
    page->set_NoteLineStyle(graphInfo);

    auto text1 = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    text1->set_FootNote(MakeObject<Note>(String(u"foot note for text 1")));
    page->get_Paragraphs()->Add(text1);

    auto text2 = MakeObject<TextFragment>(String(u"This is yet another sample text with a footnote."));
    text2->set_FootNote(MakeObject<Note>(String(u"foot note for text 2")));
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

### 脚注に画像と表の追加

入力ディレクトリからlogo.jpgを読み取ります。20ポイント×20ポイントの画像、インラインテキスト、2行の表を用いて注釈の段落コレクションを構築し、その注釈を断片に添付します。

1. 本文テキスト断片を含むページを作成し、[Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/)を準備します。
1. `logo.jpg` から20ポイント×20ポイントの画像、インラインテキスト、および2行の表をノートの段落に追加してください。
1. メモを[FootNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を介して本文断片に添付してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddFootnoteWithImageAndTable(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto text = MakeObject<TextFragment>(String(u"This is a sample text with a footnote."));
    page->get_Paragraphs()->Add(text);

    auto note = MakeObject<Note>();

    auto imageNote = MakeObject<Image>();
    imageNote->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    imageNote->set_FixHeight(20);
    imageNote->set_FixWidth(20);
    note->get_Paragraphs()->Add(imageNote);

    auto textNote = MakeObject<TextFragment>(String(u"This is the footnote content."));
    textNote->get_TextState()->set_FontSize(20);
    textNote->set_IsInLineParagraph(true);
    note->get_Paragraphs()->Add(textNote);

    auto table = MakeObject<Table>();
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,1"));
    table->get_Rows()->Add()->get_Cells()->Add(String(u"Cell 1,2"));
    note->get_Paragraphs()->Add(table);

    text->set_FootNote(note);
    document->Save(outputFile);
}
```

### 終注を追加

EndNoteを介してメモを添付し、入力ディレクトリからlorem.txtの5部を本文のコンテンツとして追加します。この例ではlorem.txtが必要です。

1. ページを作成し、[EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を通じて主なフラグメントに [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) を添付してください。
1. 入力ディレクトリから `lorem.txt` を読み取り、本文テキストとしてそのコピーを5つ追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnote(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

### カスタム脚注マーカーの設定

脚注を添付し、そのテキストマーカーを3つのアスタリスクに設定した上で、入力ディレクトリから lorem.txt のコピーを5つ追加します。

1. ページを作成し、[EndNote](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を通じて主なフラグメントに [Note](https://reference.aspose.com/pdf/cpp/aspose.pdf/note/) を添付してください。
1. 注の `Text` マーカーを3つのアスタリスクに設定してください。
1. `lorem.txt` を読み取り、本文として5つのコピーを追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Note.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddEndnoteCustomText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto textFragment = MakeObject<TextFragment>(String(u"This is a sample text with an endnote."));
    textFragment->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    textFragment->get_TextState()->set_FontSize(14);
    textFragment->set_EndNote(MakeObject<Note>(String(u"This is the EndNote content.")));
    textFragment->get_EndNote()->set_Text(String(u"***"));
    page->get_Paragraphs()->Add(textFragment);

    String textContent =
        System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; i++)
    {
        auto text = MakeObject<TextFragment>(textContent);
        text->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
        text->get_TextState()->set_FontSize(14);
        page->get_Paragraphs()->Add(text);
    }

    document->Save(outputFile);
}
```

## レイアウトとページ制御

### 新しいページに表を作成します

5行3列の表を作成し、それをページの段落に追加する前に IsInNewPage を設定します。

1. ページを持つ [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、3列でセルの罫線を持つ表を設定してください。
1. 5行を設定し、[IsInNewPage](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) をこのテーブルで有効化してください。
1. テーブルをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ForceNewPage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String(u"150 150 150"));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::All));

    for (int i = 0; i < 5; i++)
    {
        auto row = table->get_Rows()->Add();
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 1"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 2"));
        row->get_Cells()->Add(String(u"Row ") + String::Format(u"{0}", i + 1) + String(u" - Col 3"));
    }

    table->set_IsInNewPage(true);
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

### インラインテキストと画像を結合します

入力ディレクトリから logo.jpg を読み込みます。最初のテキスト断片、インラインで30×30ポイントの画像、インラインの継続断片、および新しい段落を開始する最後の断片を追加します。

1. ページを作成し、開始用のテキスト断片を追加してください。
1. `logo.jpg` を 30×30 ポイントの画像として読み込み、その画像および継続断片に対して [IsInLineParagraph](https://reference.aspose.com/pdf/cpp/aspose.pdf/baseparagraph/) を有効化してください。
1. 画像と継続断片を追加した後、最終断片を新しい段落として追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingInlineParagraphProperty(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto fragment1 = MakeObject<TextFragment>(String(u"This is the first part of the paragraph. "));
    fragment1->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment1->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment1);

    auto image = MakeObject<Image>();
    image->set_IsInLineParagraph(true);
    image->set_File(System::IO::Path::Combine(inputFile, String(u"logo.jpg")));
    image->set_FixHeight(30);
    image->set_FixWidth(30);
    page->get_Paragraphs()->Add(image);

    auto fragment2 = MakeObject<TextFragment>(String(u"This is the second part of the same paragraph."));
    fragment2->set_IsInLineParagraph(true);
    fragment2->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment2->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment2);

    auto fragment3 = MakeObject<TextFragment>(String(u"This is a new paragraph."));
    fragment3->get_TextState()->set_Font(FontRepository::FindFont(String(u"Arial")));
    fragment3->get_TextState()->set_FontSize(14);
    page->get_Paragraphs()->Add(fragment3);

    document->Save(outputFile);
}
```

### 2列の PDF の作成

水平線と見出しを追加し、その後、キャプションと lorem.txt の5つのコピーを2列の FloatingBox 内に配置します。列幅は230ポイント、列間隔は5ポイントとします。

1. ページ余白を設定し、ページを追加した後、水平線と見出しを挿入します。
1. [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/)を230ポイントの列を2つと5ポイントのギャップを持つように設定してください。
1. キャプションと`lorem.txt`の5つのコピーをボックスに追加し、その後、そのボックスをページに追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/BoundsCheckableList/BoundsCheckableList.h>
#include <Aspose.PDF.Cpp/Generator/ColumnInfo.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Graph.h>
#include <Aspose.PDF.Cpp/Generator/Drawing/Line.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <system/array.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateMultiColumnPdf(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_PageInfo()->get_Margin()->set_Left(40);
    document->get_PageInfo()->get_Margin()->set_Right(40);
    auto page = document->get_Pages()->Add();
    auto rule = MakeObject<Aspose::Pdf::Drawing::Graph>(500.0, 2.0);
    rule->get_Shapes()->Add(MakeObject<Aspose::Pdf::Drawing::Line>(MakeArray<float>({1, 2, 500, 2})));
    page->get_Paragraphs()->Add(rule);
    auto heading = MakeObject<TextFragment>(u"How to Steer Clear of Money Scams");
    heading->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    heading->get_TextState()->set_FontSize(18);
    page->get_Paragraphs()->Add(heading);
    auto box = MakeObject<FloatingBox>();
    box->get_ColumnInfo()->set_ColumnCount(2);
    box->get_ColumnInfo()->set_ColumnSpacing(u"5");
    box->get_ColumnInfo()->set_ColumnWidths(u"230 230");
    auto caption = MakeObject<TextFragment>(u"By A Googler (The Official Google Blog)");
    caption->get_TextState()->set_FontSize(8);
    caption->get_TextState()->set_LineSpacing(2);
    box->get_Paragraphs()->Add(caption);
    auto text = System::IO::File::ReadAllText(System::IO::Path::Combine(inputFile, u"lorem.txt"));
    for (int i = 0; i < 5; ++i) box->get_Paragraphs()->Add(MakeObject<TextFragment>(text));
    page->get_Paragraphs()->Add(box);
    document->Save(outputFile);
}
```

### カスタムタブストップを使用してテキストを整列させます

右揃え、中央揃え、左揃えを用い、それぞれに実線、ダッシュ、ドットのドットリーダーを使用して、100ポイント、200ポイント、300ポイントにストップを定義します。#$TABプレースホルダーを使用して、ヘッダーとデータテキストを整列させます。

1. ページを作成し、[TabStops](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/tabstops/)を使用して100ポイント、200ポイント、300ポイントにストップを定義します。  ZXERAB0126XZ ストップを右揃え、中央揃え、左揃えに設定し、それぞれsolid（実線）、dash（破線）、dot（点線）のリーダーを使用してください。
1. タブ位置を右揃え、中央揃え、左揃えに設定し、それぞれ実線、破線、点線のリーダーを指定してください。
1. タブストップを使用してヘッダーとデータフラグメントを構築し、`#$TAB` を使用してテキストを整列させます。
1. フラグメントをページの段落に追加してください。
1. PDF を `outputFile` に [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TabStop.h>
#include <Aspose.PDF.Cpp/Text/TabStops.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextSegment.h>
#include <Aspose.PDF.Cpp/Text/TextSegmentCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CustomTabStops(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();

    auto tabStops = MakeObject<TabStops>();
    auto tabStop1 = tabStops->Add(100);
    tabStop1->set_AlignmentType(TabAlignmentType::Right);
    tabStop1->set_LeaderType(TabLeaderType::Solid);

    auto tabStop2 = tabStops->Add(200);
    tabStop2->set_AlignmentType(TabAlignmentType::Center);
    tabStop2->set_LeaderType(TabLeaderType::Dash);

    auto tabStop3 = tabStops->Add(300);
    tabStop3->set_AlignmentType(TabAlignmentType::Left);
    tabStop3->set_LeaderType(TabLeaderType::Dot);

    auto header =
        MakeObject<TextFragment>(String(u"This is an example of forming table with TAB stops"), tabStops);
    auto text0 = MakeObject<TextFragment>(String(u"#$TABHead1 #$TABHead2 #$TABHead3"), tabStops);
    auto text1 = MakeObject<TextFragment>(String(u"#$TABdata11 #$TABdata12 #$TABdata13"), tabStops);

    auto text2 = MakeObject<TextFragment>(String(u"#$TABdata21 "), tabStops);
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data22 ")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"#$TAB")));
    text2->get_Segments()->Add(MakeObject<TextSegment>(String(u"data23")));

    page->get_Paragraphs()->Add(header);
    page->get_Paragraphs()->Add(text0);
    page->get_Paragraphs()->Add(text1);
    page->get_Paragraphs()->Add(text2);

    document->Save(outputFile);
}
```

## 関連するテキストトピック

- [テキストの操作](/pdf/ja/cpp/working-with-text/)
- [C++ で PDF にテキストを追加する](/pdf/ja/cpp/add-text-to-pdf-file/)
- [C++ で PDF のテキストにツールチップを追加する](/pdf/ja/cpp/pdf-tooltip/)
- [C++ で FloatingBox を使用して PDF をレイアウトする](/pdf/ja/cpp/floating-box/)
- [PDF のテキストを C++ に置き換える](/pdf/ja/cpp/replace-text-in-pdf/)
- [C++ の PDF テキストを回転](/pdf/ja/cpp/rotate-text-inside-pdf/)
- [C++ の PDF テキストを検索して抽出](/pdf/ja/cpp/search-and-get-text-from-pdf/)

追加の型およびメンバーについては、[Aspose.PDF C++ APIリファレンス](https://reference.aspose.com/pdf/cpp/) を参照してください。
