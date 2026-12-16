---
title: C++ の領域ベースのテキスト抽出
linktitle: 領域ベースの抽出
type: docs
weight: 20
url: /ja/cpp/region-based-extraction/
description: ページの矩形からテキストを抽出し、Aspose.PDF for C++ を使用した提供された段落ジオメトリの例を検査します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でページ矩形内の PDF テキストを抽出する
Abstract: Aspose.PDF for C++ を使用して、選択したページ上の矩形に PDF テキスト抽出を制限する方法を学びます。TextSearchOptions と LimitToPageBounds を設定し、次に TextAbsorber を使用して領域のテキストをファイルに書き込みます。
---

## 矩形からテキストの抽出

抽出を選択したページの指定領域に限定する。

ページ座標系で有効なページ番号と矩形を指定する。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 提供された [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/). を使用して [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) と [TextSearchOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textsearchoptions/) を作成してください。
1. LimitToPageBounds を有効にし、検索オプションを割り当てます。
1. pageNumber を選択し、absorber に設定して Accept() を呼び出してください。
1. 抽出したテキストを出力ファイルに書き込んでください。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextSearchOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextFromRegion(
    System::String inputFile,
    System::String outputFile,
    int pageNumber,
    System::SharedPtr<Rectangle> rectangle)
{
    auto document = MakeObject<Document>(inputFile);
    auto absorber = MakeObject<TextAbsorber>();
    auto options = MakeObject<TextSearchOptions>(rectangle);
    options->set_LimitToPageBounds(true);
    absorber->set_TextSearchOptions(options);
    document->get_Pages()->idx_get(pageNumber)->Accept(absorber);
    System::IO::File::WriteAllText(outputFile, absorber->get_Text());
}
```
