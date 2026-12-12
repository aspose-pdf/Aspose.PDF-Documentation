---
title: C++ で PDF の画像を検査する
linktitle: 画像を取得して検索
type: docs
weight: 50
url: /ja/cpp/search-and-get-images-from-pdf-document/
description: Aspose.PDF for C++ を使用して、最初の PDF ページ上の画像配置サイズ、座標、解像度、色タイプ、描画変換を検査する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の画像ジオメトリ、解像度、色タイプを読み取る
Abstract: Aspose.PDF for C++ を使用して、画像の配置座標、寸法、解像度、色タイプを検査する方法を学びます。また、例では描画行列を追跡し、最初のページで表示される画像サイズと実効解像度を計算します。
---

Aspose.PDF for C++ を使用して、最初の PDF ページにおける画像の配置寸法、座標、解像度、色タイプ、および描画変換を検査します。

## 画像配置パラメータを読み取る

配置の寸法と座標は、PDF ポイントで表され、ソース画像のピクセルではありません。outputFile パラメータは使用されず、結果はコンソールに書き込まれます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). でページ 1 を訪問する
1. 各 [ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/). を反復処理する
1. 配置の [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) の幅、高さ、左下座標を読み取ってください。
1. 水平および垂直解像度を読み取り、結果を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void ExtractParams(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto rect = placement->get_Rectangle();
        std::cout << "image width: " << rect->get_Width() << "\nimage height: " << rect->get_Height()
                  << "\nimage LLX: " << rect->get_LLX() << "\nimage LLY: " << rect->get_LLY()
                  << "\nimage horizontal resolution: " << placement->get_Resolution()->get_X()
                  << "\nimage vertical resolution: " << placement->get_Resolution()->get_Y() << std::endl;
    }
}
```

## 画像配置の色タイプを数える

これは検出された配置数をカウントします。そのため、1つの画像リソースが複数回カウントされる可能性があります。BlackAndWhite と Undefined の結果は合計に含まれますが、いずれのカテゴリカウンタにも含まれません。outputFile パラメータは使用されていません。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ 1 を [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). で訪問する
1. 各配置 [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/). から [GetColorType()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) を読み取ってください。
1. [ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) の値である Grayscale と Rgb をカウントします。
1. 総配置数と 2 つのカテゴリのカウントを出力してください。

```cpp
#include <Aspose.PDF.Cpp/ColorType.h>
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

void ExtractTypes(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    page->Accept(absorber);
    int gray = 0, rgb = 0;
    for (auto& placement : absorber->get_ImagePlacements())
    {
        auto type = placement->get_Image()->GetColorType();
        if (type == ColorType::Grayscale)
            ++gray;
        if (type == ColorType::Rgb)
            ++rgb;
    }
    std::cout << "Total Images = " << absorber->get_ImagePlacements()->get_Count()
              << "\nGrayscale Images = " << gray << "\nRGB Images = " << rgb << std::endl;
}
```

## 描画行列と実効解像度を検査します

この例は、最初のページのコンテンツストリームにおける直接画像呼び出しを検査します。Form XObject を再帰的に走査したり、インライン画像を報告したりしません。outputFile パラメータは使用されていません。

1. 入力の PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ 1 を選択し、その [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/). を取得してください。
1. ID [Matrix](https://reference.aspose.com/pdf/cpp/aspose.pdf/matrix/). を使用してスタックを初期化してください。
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) および [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 演算子を追跡し、[ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) 変換を適用する。
1. 各 [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) 演算子で指定される画像リソースについて、行列から表示幅と表示高さを計算する。
1. サイズがゼロの結果はスキップし、解像度はピクセルサイズに72を乗じて表示サイズで割ることで計算する。
1. リソース名、表示サイズ、および有効解像度を出力してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DOM/Matrix.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>


#include <system/io/file.h>
#include <vector>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void ExtractInformation(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    auto images = page->get_Resources()->get_Images();
    std::vector<SharedPtr<Matrix>> states{MakeObject<Matrix>(1, 0, 0, 1, 0, 0)};
    for (auto& op : page->get_Contents())
    {
        if (System::ExplicitCast<GSave>(op))
            states.push_back(MakeObject<Matrix>(states.back()));
        else if (System::ExplicitCast<GRestore>(op))
        {
            if (states.size() > 1)
                states.pop_back();
        }
        else if (auto concatenate = System::ExplicitCast<ConcatenateMatrix>(op))
        {
            states.back() = states.back()->Multiply(concatenate->get_Matrix());
        }
        else if (auto draw = System::ExplicitCast<Do>(op))
        {
            const auto name = draw->get_Name();
            if (images->get_Names()->Contains(name))
            {
                auto image = images->idx_get(name);
                auto& matrix = states.back();
                double width = std::hypot(matrix->get_A(), matrix->get_B());
                double height = std::hypot(matrix->get_C(), matrix->get_D());
                if (width == 0 || height == 0)
                    continue;
                std::cout << name << " image (" << width << ":" << height << "): res "
                          << image->get_Width() * 72 / width << " x " << image->get_Height() * 72 / height
                          << std::endl;
            }
        }
    }
}
```
