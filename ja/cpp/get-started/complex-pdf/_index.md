---
title: C++ で画像、テキスト、およびテーブルを含む PDF を作成する
linktitle: 複雑な PDF を作成する
type: docs
weight: 30
url: /ja/cpp/complex-pdf-example/
description: Aspose.PDF for C++ を使用して、画像、スタイル付きの見出しと段落、および2列の表を含む PDF を構築します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ PDF で画像、スタイル設定されたテキスト、およびテーブルを組み合わせる
Abstract: Aspose.PDF for C++ を使用して、画像、中央寄せの見出し、説明文、およびフォーマットされた時刻表を含む PDF を作成します。この例では、テーブルの罫線、セルのパディング、ヘッダーの色、および10行分のサンプル出発時刻を設定します。
---

ComplexExample 関数は、画像、見出し、説明文、および2列のテーブルを新しい PDF に組み合わせます。そのフェリーの見出しと出発時刻は、サンプル コンテンツです。

C++ SDK の Aspose.PDF を設定し、Arial、Times New Roman、Helvetica を使用可能にします。画像ファイルのパスを imageFile として、書き込み可能な PDF のパスを outputFile として指定します。

## ドキュメントのコンテンツを構築します

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を持つページを追加してください。
1. imageFile を [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) で追加し、[Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) (20, 730, 120, 830) を使用してください。
1. 24 ポイントの Arial フォント、中央揃え、ソース位置 (130, 720) で見出し [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を作成してください。
1. この見出しをページ [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに追加してください。
1. Times New Roman、14ポイント、左揃えで説明文 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) を作成し、ページに追加してください。
1. 幅200単位の2列を持つ [Table](https://reference.aspose.com/pdf/cpp/aspose.pdf/table/) を作成してください。
1. テーブルとセルの枠線を [BorderInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/borderinfo/), で設定し、 [MarginInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/margininfo/), でパディングを追加し、デフォルトのセルフォントを [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/). で指定してください。
1. ヘッダー行を [Rows::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/add/) で追加し、セルに「Departs City」と「Departs Island」を設定し、背景色をグレー、文字色を「WhiteSmoke」にしてください。
1. データ行を [Rows](https://reference.aspose.com/pdf/cpp/aspose.pdf/rows/) および [Cells](https://reference.aspose.com/pdf/cpp/aspose.pdf/cells/), で10行追加し、開始時間は06:00として、各セルごとに30分ずつ進めます。
1. テーブルをページの [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに追加してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Table/Table.h>
#include <Aspose.PDF.Cpp/Table/Row.h>
#include <Aspose.PDF.Cpp/Table/Rows.h>
#include <Aspose.PDF.Cpp/Table/Cell.h>
#include <Aspose.PDF.Cpp/Table/Cells.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>
#include <Aspose.PDF.Cpp/Text/Position.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ComplexExample(String imageFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(imageFile, MakeObject<Rectangle>(20, 730, 120, 830));
    auto header = MakeObject<TextFragment>(u"New ferry routes in Fall 2029");
    header->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    header->get_TextState()->set_FontSize(24);
    header->set_HorizontalAlignment(HorizontalAlignment::Center);
    header->set_Position(MakeObject<Position>(130, 720));
    page->get_Paragraphs()->Add(header);
    auto description = MakeObject<TextFragment>(u"Visitors must buy tickets online and tickets are limited to 5,000 per day. "
        u"Ferry service is operating at half capacity and on a reduced schedule. Expect lineups.");
    description->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    description->get_TextState()->set_FontSize(14);
    description->set_HorizontalAlignment(HorizontalAlignment::Left);
    page->get_Paragraphs()->Add(description);
    auto table = MakeObject<Table>();
    table->set_ColumnWidths(u"200 200");
    table->set_Border(MakeObject<BorderInfo>(BorderSide::Box, 1.0f, Color::get_DarkSlateGray()));
    table->set_DefaultCellBorder(MakeObject<BorderInfo>(BorderSide::Box, 0.5f, Color::get_Black()));
    table->set_DefaultCellPadding(MakeObject<MarginInfo>(4.5, 4.5, 4.5, 4.5));
    table->get_Margin()->set_Bottom(10);
    table->get_DefaultCellTextState()->set_Font(FontRepository::FindFont(u"Helvetica"));
    auto row = table->get_Rows()->Add();
    for (const auto& title : {u"Departs City", u"Departs Island"}) {
        auto cell = row->get_Cells()->Add(title);
        cell->set_BackgroundColor(Color::get_Gray());
        cell->get_DefaultCellTextState()->set_ForegroundColor(Color::get_WhiteSmoke());
    }
    int minutes = 6 * 60;
    for (int index = 0; index < 10; ++index) {
        row = table->get_Rows()->Add();
        for (int column = 0; column < 2; ++column, minutes += 30) {
            row->get_Cells()->Add(String::Format(u"{0:D2}:{1:D2}", minutes / 60, minutes % 60));
        }
    }
    page->get_Paragraphs()->Add(table);
    document->Save(outputFile);
}
```

ComplexExample(imageFile, outputFile) を実行した後、保存された PDF を確認して、画像の配置、テキストの書式、および表のレイアウトを検証します。
