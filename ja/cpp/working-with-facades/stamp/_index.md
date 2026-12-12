---
title: "C++ で PDF の画像とテキストスタンプを設定します"
linktitle: "スタンプクラス"
type: docs
weight: 150
url: /ja/cpp/stamp-class/
description: "Aspose.PDF for C++ を使用して、配置、回転、透明度、およびページ選択機能付きの画像、PDF ページ、およびテキストスタンプを作成します。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ で PDF スタンプオブジェクトを設定および適用する"
Abstract: "Stamp ファサードを PdfFileStamp と組み合わせて使用し、画像、PDF ページ、およびフォーマット済みテキストを適用します。この例では、原点、サイズ、回転、背景配置、不透明度、および対象ページを設定します。"
---

[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、配置、回転、透過、およびページ選択を備えた画像、PDF-ページ、およびテキストスタンプを作成します。

これらの例では、Aspose::Pdf::Facades::Stamp を使用しています。必要な画像またはステンシル PDF ファイルを提供してください。PDF ページのサンプルでは、ステンシル元の 1 ページを使用します。

スニペットは、各自の SDK インクルードおよび例の名前空間を備えた独立したサンプル関数です。Aspose.PDF for C++ SDK を設定し、サンプルで参照される入力リソースを用意し、書き込み可能な出力パスを選択してください。例では、元のフィールド名、ページインデックス、座標、およびオプションをそのまま保持します。

## スタンプのワークフロー

- [背景画像ステmppを追加](#add-background-image-stamp)
- [画像ステmppを追加](#add-image-stamp)
- [PDF ページをステmppとして追加  ZXERAB00162XZ ローテーションスタンプを PDF に追加](#add-pdf-page-as-stamp)
- [PDF に回転するスタンプを追加](#add-rotating-stamp-to-pdf)
- [スタンプを特定のページに追加](#add-stamp-to-specific-pages)
- [テキスト状態付きのテキストスタンプを追加](#add-text-stamp-with-text-state)

## 背景画像ステmppを追加 {#add-background-image-stamp}

画像スタンプをページコンテンツの背面に、不透明度0.35、回転45度、サイズ160×80、原点(200, 300)で適用する。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) および [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. スタンプイメージを [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) にバインドします。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)を使用して背景として設定します。例の値を使用してください。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、例の値を通じて不透明度を設定してください。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、例示された値で品質を設定してください。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、例の値で回転を設定してください。
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) で画像スタンプのサイズを設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## 画像ステmppを追加 {#add-image-stamp}

ID 1 の画像スタンプを座標 (36, 520) に適用します。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) および [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. スタンプイメージを [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) にバインドします。
1. 例示値を使用して[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)でスタンプIDを設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## PDF ページをスタンプとして追加します {#add-pdf-page-as-stamp}

stampPdf のページ 1 を、対象 PDF のページ 1 の座標 (36, 250) にスタンプとして使用します。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) および [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. ソース PDF ページを [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/) にバインドします。
1. 例示値を使用して [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) 経由でページ番号を設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## PDF に回転するスタンプの追加 {#add-rotating-stamp-to-pdf}

サイズ 100×100 の画像スタンプをページ 1 に配置し、ページの幅と高さの半分の位置に設置して、90 度回転させます。

1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)、[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)、および[PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)を作成してください。
1. スタンプイメージを [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) にバインドします。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)を使用して背景として設定します。例の値を使用してください。
1. 例示された値を使用して[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)を通じてページを設定してください。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、例の値で回転を設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/)でページ幅を読み取ってください。
1. [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/)でページ高さを読み取ってください。
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) で画像スタンプのサイズを設定してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## スタンプを特定のページに追加 {#add-stamp-to-specific-pages}

画像スタンプをページ1に制限し、サイズを120×60、原点を(400, 40)とします。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) および [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. スタンプイメージを [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/) にバインドします。
1. 例示された値を使用して[Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/)を通じてページを設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/) で画像スタンプのサイズを設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## テキスト状態付きのテキストスタンプを追加 {#add-text-stamp-with-text-state}

フォーマットされた承認テキストと TextState をステンプにバインドし、(36, 700) の位置に 15 度回転させて適用します。

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)を使用して、テキストのコンテンツとフォーマットを作成してください。
1. [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/)を通じてテキストの表示を設定してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) および [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/) で書式設定されたスタンプテキストをバインドします。
1. [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/) でスタンプテキストのスタイルを設定してください。
1. [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/) を使用してスタンプの配置を設定してください。
1. [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) を使用して、例の値で回転を設定してください。
1. [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して、設定されたスタンプを適用してください。
1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` を使用して、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
