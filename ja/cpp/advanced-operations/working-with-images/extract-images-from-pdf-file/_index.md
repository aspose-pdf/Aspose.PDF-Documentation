---
title: C++ で PDF から画像を抽出する
linktitle: 画像の抽出
type: docs
weight: 30
url: /ja/cpp/extract-images-from-pdf-file/
description: 埋め込み PDF 画像の保存、特定の領域内にある配置位置を持つ画像の抽出、および Aspose.PDF for C++ を使用した画像の代替テキストの読み取り。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF 画像のエクスポートおよび代替テキストの読み取り
Abstract: PDF の埋め込み画像の保存方法、および Aspose.PDF for C++ を使用したページ領域による画像配置のフィルタリング方法を学習します。別の例では、代替テキストを読み取り、検出された各配置に対して返された最初の項目を出力します。
---

C++ 向けの Aspose.PDF を使用した、埋め込み PDF 画像の保存、特定の領域内にある配置位置を持つ画像の抽出、および画像の代替テキストの読み取り。

## 最初の画像の保存

入力には、1 ページ目に少なくとも 1 つの画像リソースが含まれている必要があります。これは、レンダリングされたページではなく、埋め込み画像をエクスポートします。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 出力ファイルストリームを作成してください。
1. ページ1の最初の[XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)リソースを選択してください。
1. 出力ストリームを使用して画像に[Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)を呼び出してください。
1. ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto output = System::IO::File::Create(outputFile);
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1)->Save(output);
    output->Close();
}
```

## 領域内に配置された画像の抽出

例えば、image_index.jpg は image_1.jpg、image_2.jpg などに変換されます。この関数は配置位置の矩形領域でフィルタリングを行い、埋め込まれた画像全体をエクスポートしますが、画像のピクセルを領域にクロップは行いません。

1. リテラルテキストのインデックスを含む出力ファイル名が必要です。
1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). でページ 1 を開いてください。
1. 領域 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) を (0, 0) から (590, 590) の間で作成してください。
1. 左下および右上配置の隅の両方が領域内に含まれているかを確認してください。
1. 一致する各 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/), に対して、その [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) を番号付きの出力ストリームに保存します。
1. 各出力ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Point.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractFromRegion(String inputFile, String outputFile)
{
    if (outputFile.Contains(u"index") == false)
    {
        std::cout << "Please provide a valid output filename containing 'index'." << std::endl;
        return;
    }
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    auto region = MakeObject<Rectangle>(0, 0, 590, 590);
    int index = 1;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        auto lower = MakeObject<Point>(rect->get_LLX(), rect->get_LLY());
        auto upper = MakeObject<Point>(rect->get_URX(), rect->get_URY());
        if (!region->Contains(lower, true) || !region->Contains(upper, true))
            continue;
        auto output = System::IO::File::Create(outputFile.Replace(u"index", String::Format(u"{0}", index++)));
        placement->get_Image()->Save(output);
        output->Close();
    }
}
```

## 画像の代替テキストを読み取ります

outputFile パラメータは未使用です：この関数はコンソールに出力を行います。各配置に対して返された代替テキストの最初のアイテムのみを表示します。GetAlternativeText() が公開されている SDK バージョンを使用してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). を使用してページ 1 に移動してください。
1. 検出された [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/) オブジェクトを順に処理します。
1. 各 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) にページを渡して [GetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) を呼び出してください。
1. 返された最初の項目を印刷します。項目が返されない場合は空文字列を印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ExtractAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto lines = placement->get_Image()->GetAlternativeText(page);
        std::cout << "Alt Text: " << (lines->get_Count() ? lines->idx_get(0) : String::Empty) << std::endl;
    }
}
```
