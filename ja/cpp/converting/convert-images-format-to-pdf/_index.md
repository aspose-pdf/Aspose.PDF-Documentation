---
title: C++で画像フォーマットをPDFに変換する
linktitle: 画像をPDFに変換する
type: docs
weight: 60
url: /ja/cpp/convert-images-format-to-pdf/
description: C++を使用してBMP、JPEG、PNG、EMF、DICOM、TIFF、CGM、およびSVG画像をPDFに変換する（Aspose.PDFを使用）。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++でラスター画像およびベクター画像からPDFを作成する
Abstract: BMP、JPEG、PNG、EMF、DICOM、TIFF、CGM、およびSVG画像をPDFにAspose.PDF for C++を使用して変換する方法を学びましょう。この例では、画像配置またはフォーマット固有のロードオプションを使用し、JPEGからのページサイズとSVGのページサイズ調整を実演しています。
---

画像ファイルをPDFドキュメントに変換し、Aspose.PDF for C++で処理します。これらの例では、画像をPDFページに配置したり、専用オプションでベクター形式を読み込んだりします。また、SVGのページサイズ調整や、JPEGビットマップから派生したページ寸法の取り扱いもカバーしています。

## BMP を PDF に変換

新しいPDFドキュメントのページにBMP画像を配置します。

1. 空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). でページを追加してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、その File プロパティを入力画像のパスに設定してください。
1. 画像をページの[Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/)コレクションに追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
//Convert BMP to PDF
void ConvertBMPtoPDF(String path_infile, String path_outfile) {
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## JPEG を PDF に変換

新しい PDF ドキュメントのページに JPEG 画像を配置します。

1. 空の [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/). を含むページを追加してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/)を作成し、そのFileプロパティを入力画像パスに設定してください。
1. ページの [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに画像を追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPEGtoPDF(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## JPEGからPDFページの寸法の設定

ビットマップを使用してJPEGの寸法を取得し、PDF ページのサイズと余白を設定します。

ソースは同じ画像オブジェクトを2回追加しています。これは、静かに修正される代わりに以下に保持されています。単一の画像配置が必要な場合は、出力をご確認ください。ビットマップのピクセル寸法は、PDFページの寸法に直接割り当てられています。この例では、画像のDPIからページサイズを計算していません。

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).でページを追加してください。
1. 画像ファイルを開き、System::Drawing::Bitmap を作成してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、ページの [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに追加してください。
1. ビットマップの寸法から[PageInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf/pageinfo/)の高さと幅を設定してください。
1. すべてのページの余白をゼロに設定してください。
1. ソースに示されているように、画像を段落のコレクションに再度追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). というファイル名で出力ファイルを保存してください。

```cpp
#include <system/io/file.h>
#include <drawing/bitmap.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/PageInfo.h>
#include <Aspose.PDF.Cpp/Generator/MarginInfo.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>


namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Text;

	void ConvertJPGtoPDF_fitsize(String path_infile, String path_outfile)
	{
		// Open document
		auto document = MakeObject<Document>();

		// Add empty page in empty document
		auto page = document->get_Pages()->Add();
		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto bitMap = MakeObject<System::Drawing::Bitmap>(fileStream);

		auto image = MakeObject<Aspose::Pdf::Image>();
		image->set_File(path_infile);

		// Add image on a page
		page->get_Paragraphs()->Add(image);

		// Set page dimensions and margins
		page->get_PageInfo()->set_Height(bitMap->get_Height());
		page->get_PageInfo()->set_Width(bitMap->get_Width());
		page->get_PageInfo()->get_Margin()->set_Bottom(0);
		page->get_PageInfo()->get_Margin()->set_Top(0);
		page->get_PageInfo()->get_Margin()->set_Right(0);
		page->get_PageInfo()->get_Margin()->set_Left(0);
		page->get_Paragraphs()->Add(image);

		// Save output document
		document->Save(path_outfile);
	}
}
```

## PNG を PDF に変換

新しいPDFドキュメントのページにPNG画像を配置します。

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).でページを追加してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、その File プロパティを入力画像のパスに設定してください。
1. 画像をページの[Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/)コレクションに追加してください。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertPNGtoPDF(String path_infile, String path_outfile)
{
	auto document = MakeObject<Document>();
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	page->get_Paragraphs()->Add(image);
	document->Save(path_outfile);
}
}
```

## EMF を PDF に変換

新しいPDFドキュメントのページにEMF画像を配置してください。

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).でページを追加してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、その File プロパティを入力画像のパスに設定してください。
1. ページの [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに画像を追加してください。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertEMFtoPDF(String path_infile, String path_outfile)
{
	// Open document
	auto document = MakeObject<Document>();

	// Add empty page in empty document
	auto page = document->get_Pages()->Add();
	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);

	// Add image on a page
	page->get_Paragraphs()->Add(image);

	// Save output document
	document->Save(path_outfile);
}
}
```

## DICOMをPDFに変換 {#convert-dicom-to-pdf}

新しいPDFドキュメントのページにDICOM画像を配置します。

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).でページを追加してください。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) を作成し、その File プロパティを DICOM のパスに設定してください。
1. FileTypeをImageFileType::Dicomに設定してください。
1. ページの [Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/) コレクションに画像を追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して出力ファイルを保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertDICOMtoPDF(String path_infile, String path_outfile)
{
	// Instantiate Document Object
	auto document = MakeObject<Document>();

	// Add a page to pages collection of document
	auto page = document->get_Pages()->Add();

	auto image = MakeObject<Aspose::Pdf::Image>();
	image->set_File(path_infile);
	image->set_FileType(Aspose::Pdf::ImageFileType::Dicom);

	page->get_Paragraphs()->Add(image);

	// Save output as PDF format
	document->Save(path_outfile);
}
}
```

## TIFFをストリーム経由でPDFに変換する

TIFFビットマップを読み込み、その画像データをメモリストリームを通じてPDF画像に渡します。

この例では、PDF ページを1枚作成し、TIFFフレームを反復処理しません。これは、マルチページTIFFのすべてのフレームをエクスポートする例ではありません。

1. 空の[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を作成し、[Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).でページを追加してください。
1. 入力TIFFを読み取り可能なストリームとして開き、System::Drawing::Bitmapを構築します。
1. [Image](https://reference.aspose.com/pdf/cpp/aspose.pdf/image/) と System::IO::MemoryStream を作成してください。
1. ビットマップをTIFFエンコーディングを使用してメモリストリームに保存してください。
1. 画像のImageStreamを設定し、それをページの[Paragraphs](https://reference.aspose.com/pdf/cpp/aspose.pdf/paragraphs/)コレクションに追加してください。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). という名前で出力ファイルを保存してください。

```cpp
#include <system/io/file.h>
#include <system/io/memory_stream.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/Generator/Image.h>
#include <Aspose.PDF.Cpp/Generator/ImageFileType.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
	void ConvertTIFFtoPDF(String path_infile, String path_outfile)
	{
		auto document = MakeObject<Document>();
		auto page = document->get_Pages()->Add();

		auto fileStream = System::IO::File::OpenRead(path_infile);
		auto pdfImage = MakeObject<Aspose::Pdf::Image>();
		auto bitmap = MakeObject<System::Drawing::Bitmap>(fileStream);
		auto imgStream = MakeObject<System::IO::MemoryStream>();
		auto imageStream = System::ExplicitCast<System::IO::Stream>(imgStream);
		bitmap->Save(imageStream, System::Drawing::Imaging::ImageFormat::get_Tiff());
		pdfImage->set_ImageStream(imageStream);
		page->get_Paragraphs()->Add(pdfImage);
		document->Save(path_outfile);
	}
}
```

## CGMをPDFに変換

CGMソースをフォーマット固有のオプションで読み込み、PDF として保存します。

1. [CgmLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/cgmloadoptions/). を作成してください。
1. 入力ファイルのパスとロードオプションを使用して、[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を構築します。
1. [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). という名前で出力ファイルを保存してください。

```cpp
#include <system/console.h>
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

#include <Aspose.PDF.Cpp/CgmLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertCGMtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<CgmLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## SVGをPDFに変換する {#convert-svg-to-pdf}

SVGソースをフォーマット固有のオプションで読み込み、PDFとして保存します。

1. Create [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. 入力ファイルのパスとロードオプションを使用して、[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) を構築します。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>

#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

namespace ConvertingExamples
{
void ConvertSVGtoPDF(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```

## ページサイズ調整付きでSVGを変換

ページサイズの自動調整を有効にし、提供された例で使用されるSVG変換エンジンを選択してください。

1. Create [SvgLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgloadoptions/).
1. AdjustPageSizeをtrueに設定してください。
1. ConversionEngine を SvgLoadOptions::ConversionEngines::NewEngine に設定してください。
1. SVGパスとオプションから[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)を構築します。
1. 出力ファイルを [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgLoadOptions.h>

using namespace System;
using namespace Aspose::Pdf;

namespace ConvertingExamples{void ConvertSVGtoPDF_Advanced(String path_infile, String path_outfile)
{
	auto options = MakeObject<SvgLoadOptions>();
	options->set_AdjustPageSize(true);
	options->ConversionEngine = SvgLoadOptions::ConversionEngines::NewEngine;
	auto document = MakeObject<Document>(path_infile, options);
	document->Save(path_outfile);
}
}
```
