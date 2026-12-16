---
title: ZUGFeRD 請求書の XML を PDF に添付します
linktitle: ZUGFeRD を PDF に添付します
type: docs
weight: 10
url: /ja/cpp/attach-zugferd/
description: C++ において、請求書の XML を PDF に添付し、関連ファイルのメタデータを設定した上で、ドキュメントを PDF/A-3A に変換します。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: C++ において、関連ファイルのメタデータを付与した請求書 XML を添付します
Abstract: Aspose.PDF for C++ を用いて、既存の請求書 XML ファイルを PDF に埋め込む方法を学びます。添付ファイルの MIME タイプおよび関連ファイルの関係を設定した上で、ドキュメントを PDF/A-3A に変換します。
---

Aspose.PDF for C++ を用いて、既存の XML 請求書を PDF に埋め込みます。このサンプルでは、添付ファイルの MIME タイプおよび関連ファイルの関係を設定し、XML をドキュメントに追加した上で、結果を PDF/A-3A に変換します。

## 請求書 XML を添付し、PDF/A-3A に変換してください

既存の PDF 請求書とその XML データを提供してください。プロジェクトを設定して、C++ 用の Aspose.PDF を含め、リンクしてください。関数を実行する前に、出力ディレクトリを作成してください。

1. ソース PDF を [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/). として開いてください。
1. XML ファイルのパスと説明を含む [FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/) を作成してください。
1. MIMEタイプを text/xml に設定してください（[FileSpecification](https://reference.aspose.com/pdf/cpp/aspose.pdf/filespecification/). 上で）
1. [AFRelationship](https://reference.aspose.com/pdf/cpp/aspose.pdf/afrelationship/) を「代替」に設定してください。
1. [EmbeddedFileCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/embeddedfilecollection/add/) を使用して、キー「factur」で添付ファイルを追加してください。
1. 出力ファイルのパスから変換ログのパスを導出します。
1. [PdfFormat](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/) を PDF_A_3A に、[ConvertErrorAction](https://reference.aspose.com/pdf/cpp/aspose.pdf/converterroraction/) を Delete に設定して [Document::Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) を呼び出してください。
1. [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/). を使用して出力 PDF を保存してください。


```cpp
#include <iostream>
#include <Aspose.PDF.Cpp/AFRelationship.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/EmbeddedFileCollection.h>
#include <Aspose.PDF.Cpp/FileSpecification.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/ConvertErrorAction.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>

using namespace System;
using namespace Aspose::Pdf;

namespace AttachZugferdExamples
{
	void AttachInvoiceZugferdFormat(System::String inputFile, System::String invoiceFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);
		String description = u"Invoice metadata conforming to ZUGFeRD standard";
		auto fileSpecification = MakeObject<FileSpecification>(invoiceFile, description);

		fileSpecification->set_MIMEType(u"text/xml");
		fileSpecification->set_AFRelationship(AFRelationship::Alternative);
		document->get_EmbeddedFiles()->Add(u"factur", fileSpecification);

		String logPath = outputFile.Replace(u".pdf", u"_log.xml");
		document->Convert(logPath, PdfFormat::PDF_A_3A, ConvertErrorAction::Delete);
		document->Save(outputFile);

		std::cout << "ZUGFeRD invoice attached to " << outputFile << std::endl;
	}
}
```
