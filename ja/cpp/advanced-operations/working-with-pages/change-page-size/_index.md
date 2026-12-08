---
title: C++ で PDF ページサイズを読み取り、変更します。
linktitle: ページサイズを変更
type: docs
weight: 30
url: /ja/cpp/change-page-size/
description: PDF ページ寸法を読み取り、回転の有無で矩形を比較し、Aspose.PDF for C++ を使用してページサイズを設定します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF の寸法を検査し、ページサイズを設定します。
Abstract: PDF のページ寸法を読み取り、Aspose.PDF for C++ を使用して回転の有無でページ矩形を比較する方法を学びます。リサイズ例では最初のページの寸法を設定します。
---

PDF のページ寸法を読み取り、回転の有無で矩形を比較し、C++ 用に Aspose.PDF を使用してページサイズを設定します。

## 最初のページサイズを読み取ります

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ 1 を選択し、[GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) を true で呼び出してください。
1. [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) の幅と高さを出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSize(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto rectangle = document->get_Pages()->idx_get(1)->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## ページサイズと回転の比較

回転の変更はメモリ上だけで行われます。この関数は PDF を保存しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [Rotation](https://reference.aspose.com/pdf/cpp/aspose.pdf/rotation/). を使用してページ1の回転を on90 に設定してください。
1. [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) を false で呼び出し、寸法を出力してください。
1. [GetPageRect()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/getpagerect/) を true で呼び出し、寸法を出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageSizeRotation(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    page->set_Rotate(Rotation::on90);
    auto rectangle = page->GetPageRect(false);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
    rectangle = page->GetPageRect(true);
    std::cout << rectangle->get_Width() << " : " << rectangle->get_Height() << std::endl;
}
```

## 最初のページサイズの設定

寸法は PDF ポイントです。この操作はページのジオメトリを変更しますが、既存のページコンテンツを明示的に拡大縮小はしません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 最初の [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/) を選択し、そのページボックスの寸法を印刷してください。
1. [SetPageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/setpagesize/) を幅 597.6、高さ 842.4 で呼び出してください。
1. 生成されたページボックスの寸法を出力してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void SetPageSize(System::String inputFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    std::cout << "Before set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    page->SetPageSize(597.6, 842.4);
    std::cout << "After set" << std::endl;
    std::cout << "CropBox: " << page->get_CropBox()->get_Width() << " x " << page->get_CropBox()->get_Height() << std::endl;
    std::cout << "TrimBox: " << page->get_TrimBox()->get_Width() << " x " << page->get_TrimBox()->get_Height() << std::endl;
    std::cout << "ArtBox: " << page->get_ArtBox()->get_Width() << " x " << page->get_ArtBox()->get_Height() << std::endl;
    std::cout << "BleedBox: " << page->get_BleedBox()->get_Width() << " x " << page->get_BleedBox()->get_Height() << std::endl;
    std::cout << "MediaBox: " << page->get_MediaBox()->get_Width() << " x " << page->get_MediaBox()->get_Height() << std::endl;
    document->Save(outputFile);
}
```
