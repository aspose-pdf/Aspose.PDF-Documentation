---
title: C++ で PDF の画像を置き換える
linktitle: 画像を置き換える
type: docs
weight: 40
url: /ja/cpp/replace-image-in-existing-pdf-file/
description: Aspose.PDF for C++ を使用して、最初の PDF ページにある画像リソースを置き換える、または最初に検出された画像の配置を置き換える。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ における PDF の画像リソースと配置の更新
Abstract: Aspose.PDF for C++ を使用して、PDF ページ上の最初の画像リソースまたは最初に検出された画像配置を置換する方法を学びます。どちらの例も、入力 PDF ディレクトリから置換用 JPEG を読み込み、更新されたドキュメントを保存します。
---

Aspose.PDF for C++ を使用して、最初の PDF ページ上の画像リソースまたは最初に検出された画像配置を置換する方法。

## 画像リソースを置き換える

入力は、ページ1のインデックス1に画像リソースを含める必要があります。リソースを置き換えると、そのリソースを使用するすべての配置に影響を与える可能性があります。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 入力 PDF ディレクトリから sample_new.jpg を開いてください。
1. 最初のページ [XImageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/) を選択し、[Replace(1, stream)](https://reference.aspose.com/pdf/cpp/aspose.pdf/ximagecollection/). を呼び出してください。
1. PDF を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。
1. 置換画像ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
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

void ReplaceImage(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    document->get_Pages()->idx_get(1)->get_Resources()->get_Images()->Replace(1, stream);
    document->Save(outputFile);
    stream->Close();
}
```

## 検出された最初の画像配置の置換

配置が見つからない場合、PDF は置換せずに保存されます。サンプルは配置を確認する前に置換ファイルを開きます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 入力 PDF ディレクトリから sample_new.jpg を開いてください。
1. [ImagePlacementAbsorber](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacementabsorber/). を使用してページ 1 を訪問します。
1. 配置が存在する場合、最初の[ImagePlacement](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)に対して[Replace()](https://reference.aspose.com/pdf/cpp/aspose.pdf/imageplacement/)をストリームとともに呼び出します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して PDF を保存してください。
1. 置換画像ストリームを閉じてください。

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
#include <Aspose.PDF.Cpp/ImagePlacement.h>
#include <Aspose.PDF.Cpp/ImagePlacementAbsorber.h>
#include <Aspose.PDF.Cpp/ImagePlacementCollection.h>

#include <system/io/file.h>

using namespace System;
using namespace Aspose::Pdf;


void ReplaceWithAbsorber(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto stream = System::IO::File::OpenRead(
        System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"sample_new.jpg"));
    auto absorber = MakeObject<ImagePlacementAbsorber>();
    document->get_Pages()->idx_get(1)->Accept(absorber);
    if (absorber->get_ImagePlacements()->get_Count() > 0)
        absorber->get_ImagePlacements()->idx_get(1)->Replace(stream);
    document->Save(outputFile);
    stream->Close();
}
```
