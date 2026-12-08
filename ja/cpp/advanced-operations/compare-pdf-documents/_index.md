---
title: C++ で PDF ドキュメントを比較する
linktitle: PDF を比較する
type: docs
weight: 130
url: /ja/cpp/compare-pdf-documents/
description: C++ で PDF のページおよびドキュメント全体を、並列表示される PDF 出力、グラフィカルなレポート、PNG 差分画像と比較します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF のページとドキュメントの違いを見つける。
Abstract: 選択されたページまたは全体の PDF ドキュメントを Aspose.PDF for C++ で比較する方法を学びます。サイドバイサイド比較、グラフィカルな PDF レポート、PNG 画像を使用して違いを確認してください。
---

C++ 用の Aspose.PDF は、選択された PDF ページまたは全体のドキュメントを比較する API を提供します。マークされたページペアには [SideBySidePdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/) を、画像ベースの違いとグラフィカルな PDF レポートには [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) を使用してください。

以下の例では、入力および出力ファイルのパスを受け取ります。プロジェクトを設定して、C++ 用の Aspose.PDF を含め、リンクし、関数を実行する前に出力ディレクトリを作成してください。

## ページを比較して差分画像のエクスポート

各入力 PDF の最初のページ間のグラフィカルな差異を PNG 画像としてエクスポートします。この例では、再構成された宛先画像も保存します。

1. 両方の入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) オブジェクトとして開いてください。
1. [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) を作成し、各ドキュメントからページ 1 を選択してください。
1. [GetDifference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) を呼び出して [ImagesDifference](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/) オブジェクトを取得してください。
1. DifferenceToImage() を使用して差分画像を生成し、変更部分を赤、背景を白で表示してください。
1. 差分画像を PNG として保存してください。
1. GetDestinationImage() で宛先画像を取得し、PNG として保存してください。
1. Dispose() で比較結果を解放します。

```cpp

#include <iostream>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/ImagesDifference.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithGetDifferenceMethod(System::String inputFile1, System::String inputFile2,
    System::String diffOutputFile, System::String destinationOutputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    auto imagesDifference = comparer->GetDifference(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1));

    auto differenceImage = imagesDifference->DifferenceToImage(Color::get_Red(), Color::get_White());
    differenceImage->Save(diffOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    auto destinationImage = imagesDifference->GetDestinationImage();
    destinationImage->Save(destinationOutputFile, System::Drawing::Imaging::ImageFormat::get_Png());
    imagesDifference->Dispose();

    std::cout << "Difference images saved to " << diffOutputFile << " and " << destinationOutputFile << std::endl;
}
```

## 特定のページを並べて比較します

各 PDF の最初のページを比較し、マークしたページを出力 PDF に保存します。入力ドキュメントの両方には少なくとも1ページ含まれている必要があります。

ページ集合のインデックスは1から始まります。別のページのペアを比較するには、選択されたインデックスを変更してください。出力を2ページ表示で開き、ペアを並べて確認してください。

1. 入力された2つのPDFファイルを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)オブジェクトとして開いてください。
1. [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).を作成してください。
1. 追加の変更マークを有効にして、[ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)を「IgnoreSpaces（空白を無視）」に設定します。
1. 各ドキュメントからページ1を選択してください。
1. 選択されたページ、出力パス、およびオプションを[SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/).に渡してください。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingSpecificPages(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1->get_Pages()->idx_get(1),
        document2->get_Pages()->idx_get(1), outputFile, options);

    std::cout << "Specific pages comparison saved to " << outputFile << std::endl;
}
```

## フル PDF ドキュメントをグラフィカルに比較する

2つのドキュメント間のグラフィカルな差分をハイライトする PDF レポートを生成します。レポート作成前に、比較感度、ハイライト色、レンダリング解像度を設定してください。

1. 両方の入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) オブジェクトとして開いてください。
1. [GraphicalPdfComparer](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/). を作成してください。
1. 比較のしきい値を3.0％、強調表示色を青に設定してください。
1. 解像度を300 dpi、[Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/). に設定してください。
1. 両方のドキュメントと出力ファイルパスを指定して [CompareDocumentsToPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/graphicalpdfcomparer/) を呼び出してください。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Comparison/GraphicalComparison/GraphicalPdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparePdfWithCompareDocumentsToPdfMethod(System::String inputFile1, System::String inputFile2,
    System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto comparer = MakeObject<GraphicalPdfComparer>();
    comparer->set_Threshold(3.0);
    comparer->set_Color(Color::get_Blue());
    comparer->set_Resolution(MakeObject<Devices::Resolution>(300));
    comparer->CompareDocumentsToPdf(document1, document2, outputFile);

    std::cout << "Graphical comparison saved to " << outputFile << std::endl;
}
```

## 文書全体を横に並べて比較する

2つの PDF ファイルをページごとに比較し、マークされた結果を1つの PDF に保存します。出力は最初の文書と2番目の文書のページを交互に並べます。

1. 両方の入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)オブジェクトとして開いてください。
1. [SideBySideComparisonOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/).を作成してください。
1. 追加の変更マークを有効にし、[ComparisonMode](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/)を「IgnoreSpaces（スペースを無視）」に設定します。
1. 両方のドキュメント、出力パス、およびオプションを [SideBySidePdfComparer::Compare()](https://reference.aspose.com/pdf/cpp/aspose.pdf.comparison/sidebysidepdfcomparer/compare/). に渡してください。
1. 生成された PDF を2ページ表示モードで開き、対応するページを並べて確認してください。

```cpp

#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySideComparisonOptions.h>
#include <Aspose.PDF.Cpp/Comparison/SideBySideComparison/SideBySidePdfComparer.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Comparison;

void ComparingEntireDocuments(System::String inputFile1, System::String inputFile2, System::String outputFile)
{
    auto document1 = MakeObject<Document>(inputFile1);
    auto document2 = MakeObject<Document>(inputFile2);
    auto options = MakeObject<SideBySideComparisonOptions>();
    options->set_AdditionalChangeMarks(true);
    options->set_ComparisonMode(ComparisonMode::IgnoreSpaces);

    SideBySidePdfComparer::Compare(document1, document2, outputFile, options);

    std::cout << "Entire document comparison saved to " << outputFile << std::endl;
}
```
