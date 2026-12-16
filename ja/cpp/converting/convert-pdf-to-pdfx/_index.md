---
title: "PDF を C++ の PDF/X に変換する"
linktitle: "PDF を PDF/X に変換する"
type: docs
weight: 115
url: /ja/cpp/convert-pdf-to-pdfx/
description: "変換オプション、出力意図、および任意のICCプロファイルを使用してPDFをPDF/X-4に変換します。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PDF を C++ を使用して PDF/X にエクスポートする"
Abstract: "出力意図として FOGRA39 を使用して PDF/X-4 の変換を設定する。この例では、入力PDF の横に期待されるファイルが存在する場合に ICC プロファイルを使用する。"
---

変換オプション、出力意図、および任意のICCプロファイルを使用してPDFをPDF/X-4に変換します。

これらの関数を実行する前に、Aspose.PDF for C++ SDKを設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡します。必要に応じて、出力ディレクトリを事前に作成してください。各関数は独立した例であり、そのオプションは他の例に引き継がれません。

変換例では`ConvertErrorAction::Delete`を使用しており、選択された規格に準拠できない要素を削除できます。変換ログを確認し、保存されたPDFの準拠性を信頼する前に検証してください。これらの例では`Convert()`の戻り値をチェックしません。

## PDF を PDF/X-4 に変換します

PDF_X_4 変換とFOGRA39 出力意図を設定します。入力PDF の隣に ISOcoated_v2_eci.icc が存在する場合、それを ICC プロファイルとして割り当てます。それ以外の場合は、この例では IccProfileFileName を設定しません。

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) として開いてください。
1. レポート パス `PDF_X_4` および `ConvertErrorAction::Delete` を使用して [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) を作成してください。
1. 入力ファイルの隣に `ISOcoated_v2_eci.icc` が存在する場合は、そのパスを `IccProfileFileName` に割り当てます。
1. `OutputIntent` を、`FOGRA39` で初期化された新しい [OutputIntent](https://reference.aspose.com/pdf/cpp/aspose.pdf/outputintent/) に設定してください。
1. オプションを [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) に渡してください。
1. 結果を [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/) で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/OutputIntent.h>
#include <system/io/file.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfX(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		auto options = MakeObject<PdfFormatConversionOptions>(logFile, PdfFormat::PDF_X_4, ConvertErrorAction::Delete);
		auto profile = System::IO::Path::Combine(System::IO::Path::GetDirectoryName(inputFile), u"ISOcoated_v2_eci.icc");
		if (System::IO::File::Exists(profile)) {
			options->set_IccProfileFileName(profile);
		}
		options->set_OutputIntent(MakeObject<OutputIntent>(u"FOGRA39"));
		document->Convert(options);
		document->Save(outputFile);
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
