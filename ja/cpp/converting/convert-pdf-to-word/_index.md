---
title: "C++ を使用して PDF を DOC および DOCX に変換する"
linktitle: "PDF を Word に変換する"
type: docs
weight: 10
url: /ja/cpp/convert-pdf-to-word/
description: "PDF を DOC または DOCX にエクスポートし、テキスト認識、行末処理、箇条書き認識、および画像解像度を設定する"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ を使用して PDF を Word にエクスポートする"
Abstract: "DocSaveOptions を使用して DOC および DOCX ファイルを作成する。個別の例では、強化されたフロー認識、行末返し、箇条書き認識、および 300 DPI の画像解像度を設定する。"
---

PDFをDOCまたはDOCX形式にエクスポートし、テキスト認識、行末の処理、箇条書きの認識、および画像解像度を設定します。

これらの関数を実行する前に、Aspose.PDF for C++ SDKを設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡します。必要に応じて、出力ディレクトリを事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

## PDFをDOC形式に変換する

WordのDOC出力については、DocSaveOptions::DocFormat::Docを選択します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)を作成してください。
1. において、`Format` を `DocSaveOptions::DocFormat::Doc` に設定します（[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内で）。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) として保存します。出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDoc(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::Doc);
		document->Save(outputFile, options);
	}
}
```

## PDF を DOCX に変換します

DOCX 出力のために DocSaveOptions::DocFormat::DocX を選択します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) を作成してください。
1. において、`Format` を `DocSaveOptions::DocFormat::DocX` に、[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内で設定してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存します。出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocx(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		document->Save(outputFile, options);
	}
}
```

## 拡張フロー認識の使用

RecognitionMode::EnhancedFlowを設定して、コンバーターが流れのあるテキストを再構成する方法を指定します。

1. 入力PDFを[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)として開いてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)を作成してください。
1. `Format` を `DocSaveOptions::DocFormat::DocX` に設定します（[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内）。
1. `Mode` を `DocSaveOptions::RecognitionMode::EnhancedFlow` に設定します（[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内）。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存します。出力パスとオプションを指定してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxEnhancedFlow(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_Mode(DocSaveOptions::RecognitionMode::EnhancedFlow);
		document->Save(outputFile, options);
	}
}
```

## 行末に改行を追加

DOCX をエクスポートする際、AddReturnToLineEnd を true に設定します。

1. 入力PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)を作成してください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)内で`Format`を`DocSaveOptions::DocFormat::DocX`に設定してください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/)内で`AddReturnToLineEnd`を`true`に設定してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithLineBreaks(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_AddReturnToLineEnd(true);
		document->Save(outputFile, options);
	}
}
```

## 箇条書きを認識

DOCX出力用にRecognizeBulletsを有効にします。

1. 入力を PDF として開き、[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) としてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) を作成してください。
1. `Format` を `DocSaveOptions::DocFormat::DocX` に設定し、[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内に保存してください。
1. `RecognizeBullets` を `true` に設定し、[DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内に保存してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存し、出力パスおよびオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxWithBullets(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_RecognizeBullets(true);
		document->Save(outputFile, options);
	}
}
```

## DOCX 画像の解像度の設定

エクスポートされる画像の ImageResolutionX および ImageResolutionY を 300 に設定します。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) を作成してください。
1. `Format` を [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内で `DocSaveOptions::DocFormat::DocX` に設定してください。
1. `ImageResolutionX` を [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内で `300` に設定してください。
1. `ImageResolutionY` を [DocSaveOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/docsaveoptions/) 内で `300` に設定してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存し、出力パスとオプションを渡してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocSaveOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToDocxImageResolution(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto options = MakeObject<DocSaveOptions>();
		options->set_Format(DocSaveOptions::DocFormat::DocX);
		options->set_ImageResolutionX(300);
		options->set_ImageResolutionY(300);
		document->Save(outputFile, options);
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
