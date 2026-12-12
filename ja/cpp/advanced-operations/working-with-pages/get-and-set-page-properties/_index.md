---
title: C++ で PDF のページプロパティを検査する
linktitle: ページプロパティの取得と設定
type: docs
weight: 70
url: /ja/cpp/get-and-set-page-properties/
description: ページ数、ページボックス、回転、カラータイプを検査し、Aspose.PDF for C++ を使用して保存前に生成されたドキュメントのページ数を計算する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ で PDF ページボックス、回転、カウント、カラーを読み取る
Abstract: Aspose.PDF for C++ を使用してページボックス、回転、ページ数、カラータイプを検査する方法を学びます。サンプルでは、保存前に生成されたドキュメントのページ数も計算します。
---

C++ 用の Aspose.PDF を使用して、ページ数、ページボックス、回転、カラータイプを検査し、保存前に生成されたドキュメントのページ数を計算する。

## ページボックスと回転を検査する

この例では C++17 の構造化束縛を使用しています。ページプロパティの変更については、このセクションのページサイズ、トリミング、および回転ガイドを参照してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. 最初の [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). を選択してください。
1. ArtBox、BleedBox、CropBox、MediaBox、TrimBox、Rect を読み取ってください。
1. 各 [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) のサイズと座標を出力してください。
1. ページ番号と回転を印刷してください。

```cpp
#include <iostream>
#include <utility>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageProperties(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    auto page = document->get_Pages()->idx_get(1);
    const std::pair<const char*, SharedPtr<Rectangle>> boxes[] = {
        {"ArtBox", page->get_ArtBox()},
        {"BleedBox", page->get_BleedBox()},
        {"CropBox", page->get_CropBox()},
        {"MediaBox", page->get_MediaBox()},
        {"TrimBox", page->get_TrimBox()},
        {"Rect", page->get_Rect()},
    };
    for (const auto& [name, box] : boxes) {
        std::cout << name << " : Height=" << box->get_Height()
        << ",Width=" << box->get_Width()
        << ",LLX=" << box->get_LLX() << ",LLY=" << box->get_LLY()
        << ",URX=" << box->get_URX() << ",URY=" << box->get_URY() << std::endl;
    }
    std::cout << "Page Number : " << page->get_Number() << std::endl;
    std::cout << "Rotate : " << static_cast<int>(page->get_Rotate()) << std::endl;
}
```

## ページ数を読み取ります

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/). からカウントを読み取ってください。
1. ページ数を印刷してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageCount(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);

    std::cout << "Page Count: " << document->get_Pages()->get_Count() << std::endl;
}
```

## 保存前にページ数を計算します

これはメモリ上に文書を作成し、入力 PDF が不要で、出力ファイルを保存しません。

1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. 300 [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) 段落を追加してください。
1. 生成されたコンテンツをレイアウトするために [ProcessParagraphs()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/processparagraphs/) を呼び出してください。
1. [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/) のカウントを読み取り、出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void GetPageCountWithoutSaving()
{
    auto document = MakeObject<Document>();

    auto page = document->get_Pages()->Add();
    for (int i = 0; i < 300; i++) {
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Pages count test"));
    }
    document->ProcessParagraphs();
    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
}
```

## ページのカラータイプを検査します

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. すべての [Page](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/). を反復処理する
1. ColorType を読み取り、[ColorType](https://reference.aspose.com/pdf/cpp/aspose.pdf/colortype/) 列挙型と比較してください。
1. 各ページの分類を出力してください。

```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/ColorType.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void GetPageColorType(System::String inputFile)
{
    auto document = MakeObject<Document>(inputFile);
    for (int pageNumber = 1; pageNumber <= document->get_Pages()->get_Count(); ++pageNumber) {
        auto colorType = document->get_Pages()->idx_get(pageNumber)->get_ColorType();
        const char* description = "undefined";
        switch (colorType) {
            case ColorType::BlackAndWhite: description = "Black and white"; break;
            case ColorType::Grayscale: description = "Gray Scale"; break;
            case ColorType::Rgb: description = "RGB"; break;
            case ColorType::Undefined: break;
        }
        std::cout << "Page # " << pageNumber << " is " << description << "." << std::endl;
    }
}
```
