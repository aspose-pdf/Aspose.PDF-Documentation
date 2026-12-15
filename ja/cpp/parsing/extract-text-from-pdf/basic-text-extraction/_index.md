---
title: C++ における基本的なテキスト抽出
linktitle: 基本的なテキスト抽出
type: docs
weight: 10
url: /ja/cpp/basic-text-extraction/
description: Aspose.PDF for C++ を使用して、すべてのページ、最初のページ、または検出された段落からテキストを抽出します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ドキュメント、ページ、および段落テキストを抽出する
Abstract: Aspose.PDF for C++ で TextAbsorber を使用して、すべての PDF ページまたは選択したページからテキストを抽出する方法を学びます。ParagraphAbsorber を使用して検出された段落を検査し、テキストを収集します。
---

C++ 用に Aspose.PDF を使用して、すべてのページ、最初のページ、または検出された段落からテキストを抽出します。

## すべてのページからテキストの抽出

ドキュメントのテキストを1つの出力ファイルに集めます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開きます。 として開いてください。
1. [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/). を作成してください。
1. absorber を page collection の Accept() メソッドに渡してください。
1. absorber の Text プロパティからテキストを読み取ってください。
1. 抽出したテキストを出力ファイルに書き込んでください。

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractTextFromAllThePages(System::String path_infile, System::String path_outfile) {


    // Open document
    auto document = MakeObject<Document>(path_infile);

    // Create TextAbsorber object to extract text
    auto textAbsorber = MakeObject<TextAbsorber>();
    // Accept the absorber for all the pages
    document->get_Pages()->Accept(textAbsorber);
    // Get the extracted text
    auto extractedText = textAbsorber->get_Text();

    System::IO::File::WriteAllText(path_outfile, extractedText);
}
```
