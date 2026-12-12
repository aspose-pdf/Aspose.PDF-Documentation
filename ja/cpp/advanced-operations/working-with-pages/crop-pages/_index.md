---
title: C++ で PDF ページをトリミング
linktitle: ページをトリミング
type: docs
weight: 40
url: /ja/cpp/crop-pages/
description: PDF ページボックスを変更するか、Aspose.PDF for C++ を使用して最初のページを最初に検出された画像配置にトリミングします。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ページボックスを設定し、画像の境界に合わせてトリミング
Abstract: PDF ページボックスを Aspose.PDF for C++ を使用して指定された矩形に変更する方法を学びます。別の例では、最初のページを最初に検出された画像配置の境界にトリミングします。
---

C++ 用の Aspose.PDF を使用して、PDF ページボックスを変更するか、最初のページを最初に検出された画像配置にトリミングします。

## ページボックスを矩形に設定します

この例では MediaBox を変更しません。ページボックスの変更は、表示領域または出力領域に影響し、ボックスの外側のコンテンツを削除することはありません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 指定された座標を使用して [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) を作成してください。
1. 最初の [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). に CropBox、TrimBox、ArtBox、BleedBox を設定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto newBox = MakeObject<Rectangle>(200, 220, 2170, 1520, true);
    document->get_Pages()->idx_get(1)->set_CropBox(newBox);
    document->get_Pages()->idx_get(1)->set_TrimBox(newBox);
    document->get_Pages()->idx_get(1)->set_ArtBox(newBox);
    document->get_Pages()->idx_get(1)->set_BleedBox(newBox);
    document->Save(outputFile);
}
```

## 最初の画像配置にクロップ

これは最初の画像配置にのみクロップし、すべてのテキスト、画像、その他のコンテンツのバウンディングボックスを計算しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/) を作成し、ページ1を処理します。
1. 画像配置が存在する場合、その矩形を最初の [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) CropBox に割り当てます。
1. それ以外の場合は、画像が見つからなかったことを表示します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void CropPageByContent(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0) {
        document->get_Pages()->idx_get(1)->set_CropBox(absorber->get_ImagePlacements()->idx_get(1)->get_Rectangle());
    } else {
        std::cout << "No images found on the first page" << std::endl;
    }
    document->Save(outputFile);
}
```
