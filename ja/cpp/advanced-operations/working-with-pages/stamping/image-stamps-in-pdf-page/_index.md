---
title: C++ で PDF に画像スタンプを追加
linktitle: 画像スタンプ
type: docs
weight: 100
url: /ja/cpp/image-stamps-in-pdf-page/
description: Aspose.PDF for C++ を使用して、位置・サイズ・回転・不透明度・品質設定で画像スタンプを追加し、フローティングボックスの背景画像を追加します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ における PDF の画像スタンプの位置とスタイル
Abstract: Aspose.PDF for C++ を使って画像スタンプの位置、寸法、回転、不透明度、および画質を設定する方法を学びましょう。また、これらの例ではフローティングボックスを介して背景画像を追加します。
---

Aspose.PDF for C++ を使用して、位置・サイズ・回転・不透明度・画質の設定が可能な画像スタンプを追加し、フローティングボックスによる背景画像を追加する方法について説明します。

## 位置指定された画像スタンプの追加

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) を imageFile から作成してください。
1. 背景モード、位置、サイズ、回転、そして不透明度を設定してください。
1. ページ 1 で [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を呼び出してください。
1. 結果を [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rotation.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStamp(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Background(true);
    imageStamp->set_XIndent(100);
    imageStamp->set_YIndent(100);
    imageStamp->set_Height(300);
    imageStamp->set_Width(300);
    imageStamp->set_Rotate(Rotation::on270);
    imageStamp->set_Opacity(0.5);

    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## 画像スタンプの品質を設定

低品質設定は画像の外観に影響を与える可能性があります。保存された出力を確認してください。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. imageFile から [ImageStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf/imagestamp/) を作成してください。
1. 品質を 10 に設定してください。
1. ページ 1 で [AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addstamp/) を呼び出してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/ImageStamp.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;

void AddImageStampWithQualityControl(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto imageStamp = MakeObject<ImageStamp>(imageFile);
    imageStamp->set_Quality(10);
    document->get_Pages()->idx_get(1)->AddStamp(imageStamp);
    document->Save(outputFile);
}
```

## フローティングボックスの背景画像の追加

これにより、AddStamp() を呼び出す代わりに、段落ベースのフローティングボックスが追加されます。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. ページ 1 を選択し、サイズが 200×100 の [FloatingBox](https://reference.aspose.com/pdf/cpp/aspose.pdf/floatingbox/) を作成してください。
1. 位置、配置、テキスト、および枠線を設定してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、それを BackgroundImage として割り当てます。
1. 背景色を設定し、ボックスをページの段落に追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Generator/BorderInfo.h>
#include <Aspose.PDF.Cpp/Generator/BorderSide.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Generator/FloatingBox.h>
#include <Aspose.PDF.Cpp/Text/Font.h>
#include <Aspose.PDF.Cpp/HorizontalAlignment.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void AddImageAsBackgroundInFloatingBox(System::String inputFile, System::String imageFile, System::String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    auto page = document->get_Pages()->idx_get(1);
    auto box = MakeObject<FloatingBox>(200.0f, 100.0f);
    box->set_Left(40);
    box->set_Top(80);
    box->set_HorizontalAlignment(HorizontalAlignment::Center);
    box->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Text in Floating Box"));
    box->set_Border(MakeObject<BorderInfo>(BorderSide::All, Color::get_Red()));

    auto image = MakeObject<Image>();
    image->set_File(imageFile);
    box->set_BackgroundImage(image);
    box->set_BackgroundColor(Color::get_Yellow());
    page->get_Paragraphs()->Add(box);

    document->Save(outputFile);
}
```
