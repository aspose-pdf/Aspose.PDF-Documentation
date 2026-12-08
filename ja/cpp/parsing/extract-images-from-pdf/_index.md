---
title: C++ での PDF からの画像抽出
linktitle: PDF からの画像抽出
type: docs
weight: 20
url: /ja/cpp/extract-images-from-the-pdf-file/
description: PDF ページ内の埋め込み画像リソースを JPEG として保存する（Aspose.PDF for C++ 使用）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ での PDF 画像の埋め込みリソースを JPEG として保存する
Abstract: PDF ページの最初の画像リソースに Aspose.PDF for C++ を使用してアクセスする方法を学習します。この例では、その XImage を JPEG エンコーディングを使用して出力ストリームに保存します。
---

C++ での PDF ページ内の埋め込み画像リソースを JPEG として保存する（Aspose.PDF 使用）

## ページ1の最初の画像の抽出

最初のページリソースコレクションから1つの画像をエクスポートする。

入力にはページ1と、それに少なくとも1つの画像リソースが含まれている必要があります。この例では、すべての画像を反復処理していません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ1を選択し、その最初の [XImage](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximage/) リソースを取得してください。
1. 書き込み可能な出力ストリームを開いてください。
1. JPEGエンコーディングを使用して画像を保存してください。
1. ストリームを閉じてください。

```cpp
#include <system/io/file.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/Resources.h>
#include <Aspose.PDF.Cpp/XImage.h>
#include <Aspose.PDF.Cpp/XImageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void ExtractImage(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto xImage = document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->idx_get(1);

    auto outputImage = System::IO::File::OpenWrite(outputFile);

    xImage->Save(outputImage, System::Drawing::Imaging::ImageFormat::get_Jpeg());
    outputImage->Close();
}
```
