---
title: C++ でのマルチカラム PDF からのテキスト抽出
linktitle: マルチカラム PDF からのテキスト抽出
type: docs
weight: 30
url: /ja/cpp/text-extraction-from-multi-column-pdf/
description: PDF のマルチカラムレイアウトでテキストのフォントサイズを縮小し、抽出スケールを設定する方法を Aspose.PDF for C++ で確認します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ でのマルチカラム PDF レイアウトのテキスト抽出調整
Abstract: PDF のテキスト抽出において、Aspose.PDF for C++ でフォントサイズの縮小と純粋な書式設定、およびスケールファクターを探索します。各例では両アプローチを示していますが、抽出順序は入力ドキュメントごとに確認が必要です。
---

## フォントサイズを縮小した後のテキスト抽出

リロードされたドキュメントからテキストを抽出する前に、メモリ上のテキスト断片のサイズを調整します。

この手法は中間ドキュメントを変更します。入力の抽出順序を確認してください。この例では、正しい列の順序が保証されません。

1. PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [TextFragmentAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragmentabsorber/) を作成し、すべてのページを処理します。
1. 各断片のフォントサイズに reduceRatio を乗算します。
1. 変更したドキュメントを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用してメモリストリームに保存します。 を使用してメモリストリームに保存してください。
1. ストリームからドキュメントを再読み込みし、[TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/).で処理する
1. 抽出したテキストを出力ファイルに書き込みます。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentCollection.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextReduceFont(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto fragmentAbsorber = MakeObject<TextFragmentAbsorber>();
    document->get_Pages()->Accept(fragmentAbsorber);
    for (auto& fragment : fragmentAbsorber->get_TextFragments()) {
        fragment->get_TextState()
            ->set_FontSize((fragment->get_TextState()->get_FontSize() * reduceRatio));
    }

    auto stream = MakeObject<System::IO::MemoryStream>();
    document->Save(stream);
    auto document2 = MakeObject<Document>(stream);
    auto textAbsorber = MakeObject<TextAbsorber>();
    document2->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```

## スケールファクターを使用してテキストの抽出

テキストフラグメントを明示的に編集せず、Pure テキストフォーマットとスケールファクターを設定します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. Pure フォーマットで [TextAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textabsorber/) と [TextExtractionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textextractionoptions/) を作成します。
1. スケールファクターを削減率（reduceRatio）に設定し、抽出オプションを適用します。
1. すべてのページを処理します。
1. 抽出したテキストをファイルに出力します。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextOptions/TextExtractionOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


void ExtractTextScaleFactor(String inputFile, String outputFile, float reduceRatio)
{
    auto document = MakeObject<Document>(inputFile);
    auto textAbsorber = MakeObject<TextAbsorber>();
    auto extractionOptions = MakeObject<TextExtractionOptions>(TextExtractionOptions::TextFormattingMode::Pure);
    extractionOptions->set_ScaleFactor(reduceRatio);
    textAbsorber->set_ExtractionOptions(extractionOptions);
    document->get_Pages()->Accept(textAbsorber);
    System::IO::File::WriteAllText(outputFile, textAbsorber->get_Text());
}
```
