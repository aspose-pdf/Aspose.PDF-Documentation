---
title: C++ で GIF、CDR、およびラスタライズされた EMF を PDF に変換する
linktitle: 追加の画像を PDF に変換する
type: docs
weight: 65
url: /ja/cpp/convert-additional-images-to-pdf/
description: GIF および CDR ファイルから PDF を作成するか、EMF を PNG にラスタライズして PDF ページに配置する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ を使用して GIF、CDR、およびラスタライズされた EMF を PDF にエクスポートする
Abstract: 固定ページ矩形内に GIF を配置し、専用オプションで CDR を読み込むか、EMF を PNG ストリームにラスタライズしてから PDF を作成する。これらの例は、既存の画像変換ガイドを補完するものです。
---

GIF および CDR ファイルから PDF を作成するか、EMF を PNG にラスタライズして PDF ページに配置する

これらの関数を実行する前に、C++ SDK の Aspose.PDF を設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡し、必要な出力ディレクトリをあらかじめ作成してください。各関数は独立した例であり、そのオプションは他の例には継承されません。

BMP、JPEG、PNG、直接EMF配置、DICOM、TIFF、CGM、SVGについては、[Convert Images to PDF](/pdf/ja/cpp/convert-images-format-to-pdf/) を参照してください。

## GIF を PDF に変換する

固定矩形 (0, 0, 595, 842) 内に新しい PDF ページを1枚作成し、その上に GIF を配置します。例ではアニメーションフレームを繰り返し処理しません。

1. 空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、ページを追加してください。
1. [Page::AddImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf/page/addimage/) を呼び出し、入力パスと (0, 0, 595, 842) にまたがる [Rectangle](https://reference.aspose.com/pdf/cpp/aspose.pdf/rectangle/) を指定してください。
1. PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;

void ConvertGifToPdf(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	page->AddImage(inputFile, MakeObject<Rectangle>(0, 0, 595, 842));
	document->Save(outputFile);
}
}
```

## CDR を PDF に変換する

CorelDRAW ファイルを CdrLoadOptions で読み込み、結果のドキュメントを PDF として保存します。

1. [CdrLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cdrloadoptions/). を作成してください。
1. `inputFile` を load オプションを使用して [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) に読み込んでください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/CdrLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertCdrToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<CdrLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## PDF を作成する前に EMF をラスタライズする

EMF を C++ 描画ライブラリを通じてレンダリングし、ビットマップをメモリ内で PNG としてエンコードして、そのストリームを PDF 画像に追加します。このワークフローでは、ソースをラスタライズし、ベクター コンテンツを保持しません。

1. System::Drawing::Image::FromFile() で EMF を読み込み、ビットマップを構築します。
1. ビットマップを MemoryStream に PNG として保存し、その位置をゼロにリセットします。
1. PDF [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) および [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/), を作成し、Image::set_ImageStream() を使用して PNG ストリームを割り当て、画像を新しいページに追加してください。
1. 画像ストリームが利用可能なうちに PDF を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <system/io/memory_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEmfToPdfRasterized(String inputFile, String outputFile)
	{
		auto emf = System::Drawing::Image::FromFile(inputFile);
		auto bitmap = MakeObject<System::Drawing::Bitmap>(emf);
		auto png = MakeObject<System::IO::MemoryStream>();
		bitmap->Save(png, System::Drawing::Imaging::ImageFormat::get_Png());
		png->set_Position(0);

		auto document = MakeObject<Document>();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_ImageStream(png);
		document->get_Pages()->Add()->get_Paragraphs()->Add(image);
		document->Save(outputFile);
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
