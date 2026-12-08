---
title: PDFにテキストスタンプをC++で追加する
linktitle: テキストスタンプ
type: docs
weight: 110
url: /ja/cpp/text-stamps-in-the-pdf-file/
description: Aspose.PDF for C++を使用して、PDFページにテキストスタンプを追加し、フォント、色、位置、回転を設定します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でPDFのテキストスタンプの位置を変更、回転し、スタイル設定を行う
Abstract: Aspose.PDF for C++を使用して、PDFページにTextStampを追加する方法を学びます。保存する前に、スタンプのフォント、色、位置、背景モード、回転を設定します。
---

PDFページにテキストスタンプを追加し、Aspose.PDF for C++を使用してそのフォント、色、位置、回転を設定します。

## スタイル付きテキストスタンプの追加

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).として開いてください。
1. Sample Stamp を含む [TextStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/textstamp/) を作成してください。
1. 背景モード、位置、および90度回転を設定してください。
1. [FontRepository](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/fontrepository/) を使用して Arial を選択し、スタンプのテキスト状態を設定してください。
1. ページ1で [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/TextStamp.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddTextStamp(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto textStamp = MakeObject<TextStamp>(u"Sample Stamp");
    textStamp->set_Background(true);
    textStamp->set_XIndent(100);
    textStamp->set_YIndent(100);
    textStamp->set_Rotate(Rotation::on90);
    textStamp->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    textStamp->get_TextState()->set_FontSize(14.0f);
    textStamp->get_TextState()->set_FontStyle(FontStyles::Bold | FontStyles::Italic);
    textStamp->get_TextState()->set_ForegroundColor(Color::get_DarkGreen());
    document->get_Pages()->idx_get(1)->AddStamp(textStamp);
    document->Save(outputFile);
}
```
