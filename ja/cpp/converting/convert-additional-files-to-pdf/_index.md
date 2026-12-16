---
title: "C++ を使用して OFD、EPS、および PCL を PDF に変換する"
linktitle: "OFD、EPS、および PCL を PDF に変換する"
type: docs
weight: 85
url: /ja/cpp/convert-additional-files-to-pdf/
description: "OFD、EPS、および PCL ファイルをフォーマット固有のオプションで読み込み、PDF として保存する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "C++ を使用して OFD、EPS、および PCL を PDF にエクスポートする"
Abstract: "OFD および PCL 入力には専用の読み込みオプションを使用し、EPS には PostScript 読み込みオプションを使用します。PCL の例では、PDF を保存する前にエラー抑制を有効にします。"
---

は、フォーマット固有のオプションを使用して OFD、EPS、PCL ファイルをロードし、PDF として保存します。

は、これらの関数を実行する前に Aspose.PDF for C++ SDK を構成します。既存の入力ファイルと書き込み可能な出力パスを渡し、必要な出力ディレクトリは事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

は、テキスト、LaTeX、Markdown、PostScript、XPS、そして XSL-FO を使用した XML については、[は、他のファイル形式を PDF に変換します。](/pdf/ja/cpp/convert-other-files-to-pdf/) を参照してください。

## は、OFD を PDF に変換します

は、OfdLoadOptions を使用して OFD ドキュメントをロードします。

1. [OfdLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/ofdloadoptions/)を作成してください。
1. ロードオプションを使用して`inputFile`を[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)にロードします。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/)で保存してください。


```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/OFD/OfdLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertOfdToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<OfdLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## EPSをPDFに変換します

PsLoadOptionsを使用してEncapsulated PostScriptドキュメントをロードします。

1. [PsLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/psloadoptions/)を作成してください。
1. は、ロードオプションを使用して[Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/)に`inputFile`をロードします。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PsLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertEpsToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PsLoadOptions>();
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## PCL を PDF に変換します

PCL ファイルを読み込む前に、PclLoadOptions::SupressErrors を true に設定してください。提供されたサンプルでは、PCL 変換エラーを抑制しています。

1. [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/) を作成してください。
1. [PclLoadOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pclloadoptions/) 内で `SupressErrors` を `true` に設定してください。
1. `inputFile` を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) にロードし、ロードオプションを使用してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PclLoadOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPclToPdf(String inputFile, String outputFile)
	{
		auto options = MakeObject<PclLoadOptions>();
		options->SupressErrors = true;
		auto document = MakeObject<Document>(inputFile, options);
		document->Save(outputFile);
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
