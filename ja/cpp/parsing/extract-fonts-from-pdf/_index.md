---
title: C++ で PDF のフォントを検査する
linktitle: PDF からフォントを抽出する
type: docs
weight: 30
url: /ja/cpp/extract-fonts-from-pdf/
description: PDF ドキュメントに使用されているフォントの名前を Aspose.PDF for C++ で一覧表示する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ の PDF 文書で使用されているフォント名を一覧表示します。
Abstract: PDF ドキュメントのフォントコレクションを Aspose.PDF for C++ で取得する方法を学びます。GetAllFonts() と FontName を使用して、埋め込みフォントファイルをエクスポートせずにフォント名を一覧表示します。
---

C++ 用の PDF ドキュメントで使用されているフォント名を Aspose.PDF で一覧表示します。

## ドキュメントのフォント名を一覧表示

ドキュメントのフォントコレクションを検査し、各フォント名を出力します。

この例ではフォント名を一覧表示しますが、埋め込まれたフォントファイルは保存しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ドキュメント フォントユーティリティを介して GetAllFonts() を呼び出してください。
1. [Font](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/font/) オブジェクトを反復処理し、FontName を読み取ってください。
1. 各フォント名を印刷してください。

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>

using namespace System;
using namespace Aspose::Pdf;
void ExtractFonts(System::String inputFile)
{

    // Open PDF document
    auto document = MakeObject<Document>(inputFile);
    auto fonts = document->get_FontUtilities()->GetAllFonts();
    for (auto& font : fonts)
    {
        Console::WriteLine(System::String(u"Font Name: {0}"), font->get_FontName());
    }
}
```
