---
title: "PDF を C++ で画像に変換する"
linktitle: "PDF を画像に変換する"
type: docs
weight: 40
url: /ja/cpp/convert-pdf-to-images/
description: "PDF ページを BMP、GIF、JPEG、PNG、またはマルチページ TIFF としてレンダリングし、SVG ファイルをエクスポートします。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ を使用して PDF を画像にエクスポートする"
Abstract: "PDF の各ページを番号付きラスタ画像ファイル（300 DPI）としてレンダリングするか、単一のマルチページ TIFF を作成する。追加の例として、PNG のフォールバックフォントを設定し、ZIP 圧縮せずに SVG をエクスポートする方法を示す。"
---

PDF ページを BMP、GIF、JPEG、PNG、またはマルチページ TIFF としてレンダリングし、SVG ファイルをエクスポートします。

これらの関数を実行する前に、Aspose.PDF for C++ SDKを設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡します。必要に応じて、出力ディレクトリを事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

## すべての PDF ページを BMP としてレンダリング

BmpDevice を使用して、すべてのページを 300 DPI でレンダリングします。各ファイル名には、1 から始まるページ番号と .bmp 拡張子が outputFile の末尾に追加されます。完全な画像ファイル名ではなく、output/page- などのプレフィックスを渡してください。

1. PDFを開き、そのPagesコレクションを取得してください。
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)を使用してイメージデバイスを作成してください。
1. ページ1からページ数まで繰り返し、各番号付き出力ファイルに対して個別のFileStreamを作成してください。
1. 現在のページに対してデバイスのProcess()メソッドを呼び出した後、出力ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/BmpDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToBmp(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<BmpDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.bmp", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## すべてのPDFページをGIFとしてレンダリングします

GifDeviceを使用してすべてのページを300DPIでレンダリングします。各ファイル名は、1始まりのページ番号と.gifをoutputFileに追加して構成されます。完全な画像ファイル名ではなく、output/page-などのプレフィックスを渡してください。

1. PDFを開き、そのPagesコレクションを取得してください。
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)を使用してイメージデバイスを作成してください。
1. ページ1からページ数まで繰り返し、各番号付き出力ファイルに対して個別のFileStreamを作成してください。
1. 現在のページに対してデバイスのProcess()メソッドを呼び出した後、出力ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/GifDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToGif(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<GifDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.gif", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## 全てのPDFページをJPEGとしてレンダリングします

JpegDeviceを使用して全ページを300 DPIでレンダリングします。各ファイル名は、1から始まるページ番号と.jpegを outputFile に追加した形式になります。完全な画像ファイル名ではなく、output/page- といったプレフィックスを渡してください。

1. PDFを開き、そのPagesコレクションを取得してください。
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)を使用してイメージデバイスを作成してください。
1. ページ1からページ数まで繰り返し、各番号付き出力ファイルに対して個別のFileStreamを作成してください。
1. 現在のページに対してデバイスのProcess()メソッドを呼び出した後、出力ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/JpegDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToJpeg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<JpegDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.jpeg", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## すべてのPDFページをPNGとしてレンダリングします

PngDeviceを使用してすべてのページを300DPIでレンダリングします。各ファイル名には、1から始まるページ番号と.pngをoutputFileに追加します。完全な画像ファイル名ではなく、output/page-などのプレフィックスを渡します。

1. PDFを開き、そのPagesコレクションを取得してください。
1. [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)を使用してイメージデバイスを作成してください。
1. ページ1からページ数まで繰り返し、各番号付き出力ファイルに対して個別のFileStreamを作成してください。
1. 現在のページに対してデバイスのProcess()メソッドを呼び出した後、出力ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPng(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## フォールバックフォントを使用してPNGをレンダリングします

RenderingOptions::DefaultFontNameをArialに設定した後、各ページを300 DPIでレンダリングします。Arialが利用可能であることを確認してください。出力ファイル名にはページ番号と.pngをappend outputFileに追加します。

1. PDFを開き、[Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300)で[PngDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/pngdevice/)を作成してください。
1. [RenderingOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/renderingoptions/)を作成し、DefaultFontNameをArialに設定し、オプションをデバイスに割り当てます。
1. すべてのページをループ処理し、各ページを番号付きのPNGストリームに変換してから、ストリームを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>
#include <Aspose.PDF.Cpp/RenderingOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Devices;

	void ConvertPdfToPngWithDefaultFont(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto pages = document->get_Pages();
		auto device = MakeObject<PngDevice>(MakeObject<Resolution>(300));
		auto renderingOptions = MakeObject<RenderingOptions>();
		renderingOptions->set_DefaultFontName(u"Arial");
		device->set_RenderingOptions(renderingOptions);
		for (int page = 1; page <= pages->get_Count(); ++page) {
			auto output = MakeObject<System::IO::FileStream>(outputFile + String::Format(u"{0}.png", page), System::IO::FileMode::Create);
			device->Process(pages->idx_get(page), output);
			output->Close();
		}
	}
}
```

## PDF を SVG にエクスポート

CompressOutputToZipArchive を無効にし、TreatTargetFileNameAsDirectory を true に設定します。出力先ディレクトリを outputFile として渡します。この例では ZIP アーカイブではなく SVG 出力を生成します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/)を作成してください。
1. `CompressOutputToZipArchive` を [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/) 内で `false` に設定してください。
1. `TreatTargetFileNameAsDirectory` を [SvgSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/svgsaveoptions/) 内で `true` に設定してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/SvgSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToSvg(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<SvgSaveOptions>();
		options->CompressOutputToZipArchive = false;
		options->TreatTargetFileNameAsDirectory = true;
		document->Save(outputFile, options);
	}
}
```

## 全ページを1つのTIFFとしてレンダリング

ページ1から文書の最終ページまでを300 DPIで単一のTIFFにレンダリングします。LZW圧縮、デフォルトの色深度、および SkipBlankPages=false を使用して、空ページを保持します。

1. PDF を開き、[TiffSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffsettings/) を作成してください。
1. Compression を LZW、Depth を Default、SkipBlankPages を false に設定してください。
1. [TiffDevice](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/tiffdevice/) を [Resolution](https://reference.aspose.com/pdf/cpp/aspose.pdf.devices/resolution/)(300) および設定で作成してください。
1. ページ 1 からページ数までを 1 つの出力ストリームとして処理し、その後クローズします。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/TiffDevice.h>
#include <Aspose.PDF.Cpp/Devices/TiffSettings.h>
#include <Aspose.PDF.Cpp/Devices/CompressionType.h>
#include <Aspose.PDF.Cpp/Devices/ColorDepth.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>
#include <system/io/file_stream.h>

namespace ConvertingExamples
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Devices;

void ConvertPdfToTiff(String inputFile, String outputFile)
{
	auto document = MakeObject<Document>(inputFile);
	auto settings = MakeObject<TiffSettings>();
	settings->set_Compression(CompressionType::LZW);
	settings->set_Depth(ColorDepth::Default);
	settings->set_SkipBlankPages(false);
	auto device = MakeObject<TiffDevice>(MakeObject<Resolution>(300), settings);
	auto output = MakeObject<System::IO::FileStream>(outputFile, System::IO::FileMode::Create);
	device->Process(document, 1, document->get_Pages()->get_Count(), output);
	output->Close();
}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
