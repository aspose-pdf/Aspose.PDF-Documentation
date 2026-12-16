---
title: "C++でPDFページにテキストと画像を追加する"
linktitle: "PdfFileMendクラス"
type: docs
weight: 90
url: /ja/cpp/pdffilemend-class/
description: "PDFページに画像と整形済みテキストを配置し、Aspose.PDF for C++を使用して合成または改行設定を行う。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++でPdfFileMendを使用してPDFにテキストと画像を配置する"
Abstract: "PdfFileMendを使用して、明示的な座標に画像と整形済みテキストを配置する。サンプルには、合成設定、改行、複数ページへのテキスト配置が含まれる。"
---

[PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を使用して、PDF ページに画像と書式設定されたテキストを配置し、合成またはワードラップを設定します。

AddImage01 から AddImage04 では、inputFile は画像パスであり、関数は新しい PDF ページを作成します。テキストの例は PDF パスを受け付けます。AddText03 は、ページ 1 と 3 にテキストを追加する前に 3 ページを追加します。

これらのスニペットは、SDK のインクルードとサンプル名前空間を持つ独立した例関数です。Aspose.PDF for C++ SDK を構成し、サンプルで参照されている入力リソースを提供し、書き込み可能な出力パスを選択します。例はソースフィールド名、ページインデックス、座標、オプションを保持します。

## PdfFileMend ワークフロー

- [新しい PDF に画像を追加する](#add-an-image-to-a-new-pdf)
- [Multiply ブレンドで画像を追加する](#add-an-image-with-multiply-blending)
- [排除ブレンドとFlateフィルタリングを適用した画像を追加する](#add-an-image-with-exclusion-blending-and-flate-filtering)
- [明示的な合成オプションを指定して画像を追加する](#add-an-image-with-explicit-compositing-options)
- [書式設定されたテキストをページに追加する](#add-formatted-text-to-a-page)
- [書式設定されたテキストの折り返しを設定する](#set-word-wrapping-for-formatted-text)
- [複数ページにテキストを追加する](#add-text-to-multiple-pages)

## 新しいPDFに画像の追加 {#add-an-image-to-a-new-pdf}

新しい1ページPDFを作成し、inputFileを矩形(10, 650, 110, 750)内に画像として追加します。

1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、ページを図のように準備します。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) とバインドします。
1. イメージを [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) で配置します。
1. 結果の PDF を [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()` で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage01(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    mender->AddImage(inputFile, 1, 10, 650, 110, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 乗算ブレンドを使用して画像の追加 {#add-an-image-with-multiply-blending}

乗算合成を使用して、新しいページ上に画像を配置する。

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) を使用して画像のブレンドおよびフィルタリングを構成してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、ページを以下のように準備する。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドする。
1. [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) を用いて画像を配置してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()` を用いて、結果の PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage02(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 除外（Exclusion）ブレンディングおよび Flate フィルタリングを適用した画像の追加 {#add-an-image-with-exclusion-blending-and-flate-filtering}

除外（Exclusion）ブレンディングおよび Flate フィルタリングを適用した画像を新しいページに配置します。

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) を用いて画像のブレンディングおよびフィルタリングを設定してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、図のようにそのページを準備します。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) でバインドします。
1. 画像を [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) で配置します。
1. 結果の PDF を [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()` で保存してください。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Exclusion, ImageFilterType::Flate);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 明示的な合成オプションを持つ画像を追加 {#add-an-image-with-explicit-compositing-options}

掛け算混合、Flateフィルタリング、および3番目の合成オプションを false に設定した画像を配置します。

1. [CompositingParameters](https://reference.aspose.com/pdf/cpp/aspose.pdf/compositingparameters/) を使用して画像のブレンドとフィルタリングを設定してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、ページを下図のように準備します。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [PdfFileMend::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addimage/) を使用して画像を配置します。
1. 結果として得られた PDF を [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()` で保存してください。

```cpp
#include <Aspose.PDF.Cpp/BlendMode.h>
#include <Aspose.PDF.Cpp/CompositingParameters.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/ImageFilterType.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImage04(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    int pageNum = 1;
    int lowerLeftX = 10;
    int lowerLeftY = 650;
    int upperRightX = 110;
    int upperRightY = 750;

    auto compositingParameters = MakeObject<CompositingParameters>(BlendMode::Multiply, ImageFilterType::Flate, false);

    mender->AddImage(inputFile, pageNum, lowerLeftX, lowerLeftY, upperRightX, upperRightY, compositingParameters);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## ページに書式設定されたテキストの追加 {#add-formatted-text-to-a-page}

「Asposeへようこそ！」をページ1の座標(10, 750)に追加する。

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)を使用してテキストの内容と書式設定を作成してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドする。
1. [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/)を使用して書式設定されたテキストを配置する。
1. 結果として得られるPDFを[PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText01(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 書式設定されたテキストのワードラップの設定 {#set-word-wrapping-for-formatted-text}

書式設定されたテキストをページ1に追加し、保存する前にWrapModeをByWordsに設定します。

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)を使用してテキストコンテンツと書式設定を作成してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)を作成してください。
1. PDFの入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/) を使用して、書式設定されたテキストを配置します。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を使用して、ラップモードを設定します。ここでは例の値を使用してください。
1. 結果のPDFを[PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()`で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Facades/WordWrapMode.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText02(String inputFile, String outputFile)
{
    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(inputFile);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    mender->AddText(message, 1, 10, 750);
    mender->set_WrapMode(WordWrapMode::ByWords);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```

## 複数のページにテキストを追加 {#add-text-to-multiple-pages}

入力PDFに3ページ追加し、指定された矩形内にページ1とページ3に書式設定されたテキストを追加します。

1. [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/)を使用して、テキストコンテンツと書式設定を作成してください。
1. [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/) を作成してください。
1. [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成または開き、表示されている通りにそのページを準備します。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. 書式設定されたテキストを [PdfFileMend::AddText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/addtext/) で配置します。
1. 結果の PDF を [PdfFileMend](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilemend/)::`Save()` で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileMend.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileMend
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddText03(String inputFile, String outputFile)
{
    auto document = MakeObject<Document>(inputFile);

    document->get_Pages()->Add();
    document->get_Pages()->Add();
    document->get_Pages()->Add();

    auto mender = MakeObject<PdfFileMend>();

    mender->BindPdf(document);

    auto message = MakeObject<FormattedText>(u"Welcome to Aspose!");

    auto pageNums = MakeArray<int32_t>({1, 3});

    float llx = 10;
    float lly = 750;
    float urx = 310;
    float ury = 760;
    mender->AddText(message, pageNums, llx, lly, urx, ury);

    mender->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileMend
```
