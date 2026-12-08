---
title: C++で PDF/E を変換し、検証する。
linktitle: PDF を PDF/E に変換する。
type: docs
weight: 110
url: /ja/cpp/convert-pdf-to-pdfe/
description: PDF を PDF/E-1 に変換し、PDF/E-1 標準に対して文書を検証する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ を使用して PDF を PDF/E にエクスポート
Abstract: 変換レポートを付けて文書を PDF/E-1 に変換します。既存の PDF を PDF/E-1 と照合し、変更せずに結果を出力します。
---

PDF を PDF/E-1 に変換し、PDF/E-1 標準に対して文書を検証します。

これらの関数を実行する前に、C++ SDK の Aspose.PDF を設定してください。既存の入力ファイルと書き込み可能な出力先パスを渡します。必要な出力ディレクトリは事前に作成してください。各関数は独立した例であり、そのオプションは他の例には引き継がれません。

変換の例では `ConvertErrorAction::Delete` を使用します。これにより、選択された規格に準拠できない要素を削除できます。変換ログを確認し、保存された PDF の規格準拠性を検証してください。これらの例では `Convert()` の戻り値をチェックしません。

## PDF を PDF/E-1 に変換する

PdfFormat::PDF_E_1 を使用し、.log.xml 変換レポートを出力し、結果の PDF を保存する

1. 入力 PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. `outputFile` から `.log.xml` レポートのパスを導出する
1. `PdfFormat::PDF_E_1` に変換するには、[Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) と `ConvertErrorAction::Delete` を使用してください。
1. 結果を[Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <system/io/path.h>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ConvertPdfToPdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		auto logFile = System::IO::Path::ChangeExtension(outputFile, u".log.xml");
		document->Convert(logFile, PdfFormat::PDF_E_1, ConvertErrorAction::Delete);
		document->Save(outputFile);
	}
}
```

## PDF/E-1 のコンプライアンスを検証する

PDF_E_1 に対して Validate() を呼び出し、そのブール結果を出力します。outputFile は変換された PDF ではなく、検証レポートの名前です。入力ドキュメントは保存も変更もされません。

1. 入力 PDF を開いてください。
1. レポートパスと [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/)::PDF_E_1. を使用して [Document::Validate()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/validate/) を呼び出してください。
1. ドキュメントが準拠しているかどうかを印刷してください。

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <iostream>

namespace ConvertingExamples
{
	using namespace System;
	using namespace Aspose::Pdf;

	void ValidatePdfE(String inputFile, String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		const bool isValid = document->Validate(outputFile, PdfFormat::PDF_E_1);
		std::cout << (isValid ? "Conforms to PDF/E." : "Does not conform to PDF/E.") << std::endl;
	}
}
```

## 関連する変換ガイド

- [PDF 変換](/pdf/ja/cpp/converting/)
