---
title: C++でPDFのヘッダーとフッターを追加する
linktitle: ヘッダーとフッターを追加する
type: docs
weight: 20
url: /ja/cpp/add-headers-and-footers-of-pdf-file/
description: Aspose.PDF for C++を使用して、テキスト、画像、HTML、LaTeX、表、およびページ番号プレースホルダーをPDFのヘッダーとフッターに追加する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++で混合コンテンツを持つPDFのヘッダーとフッターを作成する
Abstract: Aspose.PDF for C++を使用して、テキスト、画像、HTML、LaTeX、および表のコンテンツをPDFのヘッダーとフッターに追加する方法を学びます。また、これらの例ではページ番号プレースホルダーの使用方法も示しています。
---

PDF のヘッダーとフッターに、テキスト、画像、HTML、LaTeX、表、およびページ番号のプレースホルダーを Aspose.PDF for C++ を使用して追加します。

## テキストのヘッダーとフッターを追加

1. ヘッダーとフッター用にそれぞれ[HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/)オブジェクトを作成してください。
1. 各オブジェクトに[TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/)を追加してください。
1. [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/).で余白を設定してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). のすべてにヘッダーとフッターを割り当てます
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsText(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo header"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Demo footer"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## 画像のヘッダーとフッターを追加

1. imageFile を使用して、個別の [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) オブジェクトを作成してください。
1. 各画像を [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/). に追加してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. マージンを設定し、[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).にヘッダーとフッターを割り当てます
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsImage(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto headerImage = MakeObject<Image>();
    headerImage->set_File(imageFile);
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(headerImage);

    auto footerImage = MakeObject<Image>();
    footerImage->set_File(imageFile);
    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(footerImage);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        auto margin = MakeObject<MarginInfo>();
        margin->set_Left(50);
        header->set_Margin(margin);
        footer->set_Margin(margin);
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## HTMLのヘッダーとフッターを追加

提供されたREADMEによると、この例はSDK 26.7.0でコンパイルは成功しましたが、保存中にHtmlFragment::ConvertToPagesから例外がスローされました。APIの使用方法は保持されているため、使用しているSDKのバージョンで確認してください。

1. 2つの[HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/)オブジェクトを作成してください。
1. [HtmlFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/htmlfragment/) の内容を各項目に追加し、余白を設定してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).のすべてにヘッダーとフッターを割り当てます
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/HtmlFragment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

// Port of AddHeaderFooterExamples.addHeaderAndFooterAsHtml.
// SDK 26.7.0 throws from HtmlFragment::ConvertToPages when saving this example.
void AddHeaderAndFooterAsHtml(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"This is an HTML <strong>Header</strong>"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<HtmlFragment>(u"Powered by <i>Aspose.PDF</i>"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## LaTeXのヘッダーとフッターを追加

フッターには、提供されたリテラル年「2025」が含まれ、ページ総数を補間します。このサンプルコンテンツを、あなたのドキュメント用に保持または適宜修正してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ数を読み取ってください。
1. 各ページに対して、[TeXFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf/texfragment/) コンテンツを含む [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) オブジェクトを作成してください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). にヘッダーとフッターを割り当てる
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Generator/TeXFragment.h>

using namespace System;
using namespace Aspose::Pdf;

void AddHeaderAndFooterAsLatex(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    int pageCount = document->get_Pages()->get_Count();
    for (int i = 1; i <= pageCount; i++) {
        auto header = MakeObject<HeaderFooter>();
        header->get_Paragraphs()->Add(MakeObject<TeXFragment>(u"This is a LaTeX Header. \\today\\", true));

        auto footer = MakeObject<HeaderFooter>();
        footer->get_Paragraphs()->Add(MakeObject<TeXFragment>(String::Format(u"\\copyright\\ 2025 My Company -- Page \\thepage\\ is {0}", pageCount), true));

        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## テーブルのヘッダーとフッターを追加

列の幅は、サンプルの固定値 594 とヘッダーまたはフッターの余白を使用します。異なるページサイズに合わせて調整してください。

1. ヘッダーおよびフッター [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/) オブジェクトを Arial フォント（[FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). から）で設定してください。
1. [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) オブジェクトを作成し、それぞれに [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) を追加してください。
1. ヘッダーとフッターのテキストを表に設定し、余白を設定します。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). のすべてにヘッダーとフッターを割り当てます
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddHeaderAndFooterAsTable(System::String inputFile, System::String outputFile)
{
    auto textStateHeader = MakeObject<TextState>();
    textStateHeader->set_Font(FontRepository::FindFont(u"Arial"));
    textStateHeader->set_FontSize(12);
    textStateHeader->set_HorizontalAlignment(HorizontalAlignment::Center);

    auto textStateFooter = MakeObject<TextState>();
    textStateFooter->set_Font(FontRepository::FindFont(u"Arial"));
    textStateFooter->set_FontSize(12);
    textStateFooter->set_HorizontalAlignment(HorizontalAlignment::Left);

    auto header = MakeObject<HeaderFooter>();
    auto footer = MakeObject<HeaderFooter>();

    auto tableHeader = MakeObject<Table>();
    tableHeader->set_ColumnWidths(String::Format(u"{0}", 594 - header->get_Margin()->get_Left() - header->get_Margin()->get_Right()));
    tableHeader->get_Rows()->Add()->get_Cells()->Add(u"This is a Table Header", textStateHeader);

    auto table = MakeObject<Table>();
    table->set_ColumnWidths(String::Format(u"{0}", 594 - footer->get_Margin()->get_Left() - footer->get_Margin()->get_Right()));
    table->get_Rows()->Add()->get_Cells()->Add(u"Powered by Aspose.PDF", textStateFooter);

    header->get_Paragraphs()->Add(tableHeader);
    footer->get_Paragraphs()->Add(table);
    footer->get_Margin()->set_Left(150);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```

## ページ番号のプレースホルダーの使用

1. [HeaderFooter](https://reference.aspose.com/pdf/cpp/aspose.pdf/headerfooter/) オブジェクトを作成してください。
1. ページ番号に $p、総ページ数に $P を使用して [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) の内容を追加してください。
1. マージンを設定してください。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/).のすべてにヘッダーとフッターを割り当てます
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Generator/HeaderFooter.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void UsingHeaderAndFooterForPageNumbering(System::String inputFile, System::String outputFile)
{
    auto header = MakeObject<HeaderFooter>();
    header->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p from $P"));

    auto footer = MakeObject<HeaderFooter>();
    footer->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Page $p / $P"));

    auto margin = MakeObject<MarginInfo>();
    margin->set_Left(50);
    margin->set_Top(20);
    header->set_Margin(margin);
    footer->set_Margin(margin);

    auto document = MakeObject<Document>(inputFile);

    for (int i = 1; i <= document->get_Pages()->get_Count(); i++) {
        document->get_Pages()->idx_get(i)->set_Header(header);
        document->get_Pages()->idx_get(i)->set_Footer(footer);
    }
    document->Save(outputFile);
}
```
