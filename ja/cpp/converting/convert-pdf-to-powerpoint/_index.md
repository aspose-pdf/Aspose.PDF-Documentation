---
title: "C++ を使用して PDF を PowerPoint に変換する"
linktitle: "PDF を PowerPoint に変換する"
type: docs
weight: 50
url: /ja/cpp/convert-pdf-to-powerpoint/
description: "デフォルトの設定、画像ベースのスライド、または設定された画像解像度を使用して PDF を PPTX にエクスポートする"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ を使用して PDF を PowerPoint にエクスポートする"
Abstract: "PptxSaveOptions を使用して PDF のコンテンツを PowerPoint にエクスポートする。デフォルトの出力と画像ベースのスライド、および個別の画像解像度設定とを比較する。"
---

デフォルト設定、画像ベースのスライド、または設定された画像解像度を使用してPDFをPPTXにエクスポートします。

これらの関数を実行する前にAspose.PDF for C++ SDKを構成してください。既存の入力ファイルと書き込み可能な出力先パスを渡し、必要な出力ディレクトリは事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

## PDFをPPTXに変換します

PptxSaveOptionsを使用してドキュメントを保存します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)を作成してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		document->Save(outputFile, options);
	}
}
```

## スライドを画像としてエクスポート

スライドを画像としてエクスポートするには、SlidesAsImagesをtrueに設定します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)を作成してください。
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)内で`SlidesAsImages`を`true`に設定してください。
1. は、[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して、出力パスとオプションを渡して結果を保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxSlidesAsImages(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_SlidesAsImages(true);
		document->Save(outputFile, options);
	}
}
```

## PPTX画像の解像度を設定

ImageResolutionを300に設定します。このバリアントではSlidesAsImagesは有効になりません。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)を作成してください。
1. `ImageResolution`を[PptxSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pptxsaveoptions/)内で`300`に設定してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) を使用して保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PptxSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPptxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<PptxSaveOptions>();
		options->set_ImageResolution(300);
		document->Save(outputFile, options);
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
