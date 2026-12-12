---
title: C++ で PDF に画像を追加する
linktitle: 画像を追加する
type: docs
weight: 10
url: /ja/cpp/add-image-to-existing-pdf-file/
description: Aspose.PDF for C++ を使用して、ページ矩形、描画演算子、Flate 圧縮、または代替テキストを含む画像付き PDF を作成します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ を使用して新しい PDF ページに画像を挿入する
Abstract: PDF ページに画像を含むページを作成する方法を Aspose.PDF for C++ で学びます。この例では、ページ矩形、描画演算子、Flate 圧縮、および代替テキストの割り当てを試みています。
---

Aspose.PDF for C++ を使用して、ページ矩形、描画演算子、Flate 圧縮、または代替テキストを含む画像付き PDF を作成する。

## 新しいページに画像の追加

以下の4つの例において、inputFile は画像ファイルであり、出力は新規に作成された PDF です。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 座標 (20, 730, 120, 830) を持つ [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) を定義する。
1. [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) に対して [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) を呼び出し、入力画像のパスと矩形を指定してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->AddImage(inputFile, MakeObject<Rectangle>(20, 730, 120, 830));
    document->Save(outputFile);
}
```

## PDF 演算子を使用して画像を描画する

行列によって画像がページの幅に合わせてスケーリングされ、垂直方向に中央に配置されます。高さのある画像はページの境界を超えて伸びる可能性があります。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、入力画像ストリームを開いてください。
1. ページを追加し、そのサイズを842ポイント×595ポイントに設定してください。
1. ストリームを[XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/)に追加し、返されたリソース名を保持してください。
1. [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) のピクセルアスペクト比から、ページ幅に合わせた画像の高さを計算します。
1. ページ内容に [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/), [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/), [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/), と [GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/) 演算子を追加してください。
1. 画像ストリームを閉じてください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddUsingOperators(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    auto images = page->get_Resources()->get_Images();
    auto name = images->Add(stream);
    auto image = images->idx_get(images->get_Count());
    double width = page->get_MediaBox()->get_Width();
    double height = width * image->get_Height() / image->get_Width();
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(
        width, 0, 0, height, 0, (page->get_MediaBox()->get_Height() - height) / 2));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## Flate 圧縮の画像の追加

固定された正方形行列は、非正方形画像の表示アスペクト比を変更できます。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/), を作成し、画像ストリームを開いて、ページを追加してください。
1. 画像を [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) に追加し、[ImageFilterType](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagefiltertype/) を Flate に設定してください。
1. [GSave](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/gsave/) と、画像を 600×600 ポイントにスケーリングする [ConcatenateMatrix](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/concatenatematrix/) を追加してください。
1. [Do](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/do/) を使用して名前付きリソースを描画し、[GRestore](https://reference.aspose.com/pdf/cpp/aspose.pdf.operators/grestore/). を使用してグラフィック状態を復元します。
1. 画像ストリームを閉じてください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Operator.h>
#include <Aspose.PDF.Cpp/OperatorCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Operators;

void AddWithFlateCompression(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto stream = System::IO::File::OpenRead(inputFile);
    auto page = document->get_Pages()->Add();
    auto name = page->get_Resources()->get_Images()->Add(stream, ImageFilterType::Flate);
    page->get_Contents()->Add(MakeObject<GSave>());
    page->get_Contents()->Add(MakeObject<ConcatenateMatrix>(600, 0, 0, 600, 0, 0));
    page->get_Contents()->Add(MakeObject<Do>(name));
    page->get_Contents()->Add(MakeObject<GRestore>());
    stream->Close();
    document->Save(outputFile);
}
```

## 画像に代替テキストの追加

この例は代替テキストの設定を試み、その結果が成功したかどうかを報告します。PDF/UA の準拠性は検証しません。TrySetAlternativeText() を公開する SDK バージョンを使用してください。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページサイズを842ポイント × 595ポイントとして追加してください。
1. ページ全体を覆う矩形を使用して、[Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) 上で [AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) を呼び出してください。
1. 最初の[XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/)リソースを選択し、説明とページを指定して [TrySetAlternativeText()](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) を呼び出してください。
1. 返された成功フラグを出力してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddWithAltText(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->SetPageSize(842, 595);
    page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 842, 595));
    bool added = page->get_Resources()->get_Images()->idx_get(1)->TrySetAlternativeText(
        u"Alternative text for image", page);
    std::cout << "Alternative text added: " << added << std::endl;
    document->Save(outputFile);
}
```
