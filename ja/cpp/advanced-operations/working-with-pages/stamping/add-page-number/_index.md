---
title: "C++でPDFにページ番号を追加する"
linktitle: "ページ番号スタンプ"
type: docs
weight: 120
url: /ja/cpp/add-page-number/
description: "最初のPDFページにページ番号スタンプを追加するか、Aspose.PDF for C++を使用してすべてのページにローマ数字スタンプを使用する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++でPDFのページに10進数またはローマ数字のスタンプを振る"
Abstract: "Aspose.PDF for C++を使用して最初のPDFページにページ番号スタンプを追加する方法を学びます。2つ目の例では、すべてのページにローマ数字スタンプを適用します。"
---

最初のPDFページにページ番号スタンプを追加するか、Aspose.PDF for C++を使用して全ページにローマ数字のスタンプを使用します。

## 最初のページに番号を振ります

最初のページのみスタンプが押されます。総ページ数はフォーマット文字列に挿入されます。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/)を作成し、#を現在のページのプレースホルダーとして使用してフォーマットを設定してください。
1. 下マージン、アラインメント、および開始番号を1に設定してください。
1. Arial を使用してテキストの状態を設定します（[FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) から）。
1. 1ページ目で [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を呼び出してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_Format(String::Format(u"Page # of {0}", document->get_Pages()->get_Count()));
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(1);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    document->get_Pages()->idx_get(1)->AddStamp(pageNumberStamp);
    document->Save(outputFile);
}
```

## すべてのページにローマ数字を振ります

1. 入力ファイル PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. StartingNumber を 42 に設定した [PageNumberStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagenumberstamp/) を作成してください。
1. は [NumberingStyle](https://reference.aspose.com/pdf/cpp/aspose.pdf/numberingstyle/) をローマ数字の大文字（NumeralsRomanUppercase）に設定してください。
1. アライメント、余白、テキスト状態を設定してください。
1. [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を、[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) ごとに呼び出してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/NumberingStyle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/PageNumberStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddPageNumStampRoman(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto pageNumberStamp = MakeObject<PageNumberStamp>();
    pageNumberStamp->set_Background(false);
    pageNumberStamp->set_BottomMargin(10);
    pageNumberStamp->set_HorizontalAlignment(HorizontalAlignment::Center);
    pageNumberStamp->set_StartingNumber(42);
    pageNumberStamp->set_NumberingStyle(NumberingStyle::NumeralsRomanUppercase);
    pageNumberStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    pageNumberStamp->get_TextState()->set_FontSize(14.0f);
    pageNumberStamp->get_TextState()->set_FontStyle(FontStyles::Bold);
    pageNumberStamp->get_TextState()->set_ForegroundColor(Color::get_BlueViolet());

    for (const auto& page : document->get_Pages()) {
        page->AddStamp(pageNumberStamp);
    }
    document->Save(outputFile);
}
```
