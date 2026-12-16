---
title: "C++ で XMP を使用してメタデータを保存"
linktitle: "XMP を使用してメタデータを保存"
type: docs
weight: 30
url: /ja/cpp/save-metadata-with-xmp/
description: "Aspose.PDF 内の PdfFileInfo ファサードを用いた C++ での XMP を使用したメタデータの保存."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo ファサードを用いた XMP を使用したメタデータの保存."
Abstract: "件名、タイトル、キーワード、作成者を設定し、XMP を使用して更新されたドキュメント情報を保存する。"
---

このタスクには[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## XMPで情報の保存

サブジェクト、タイトル、キーワード、クリエーターを設定し、更新されたドキュメント情報をXMPで保存します。

1. 入力PDFのパスを使用して[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を作成してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を使用して、例の値を用いてサブジェクトを設定してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を使用して、例の値を用いてタイトルを設定してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) を使用し、例示された値でキーワードを設定してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) を使用し、例示された値で作成者を設定してください。
1. [PdfFileInfo::SaveNewInfoWithXmp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/savenewinfowithxmp/) を使用し、ドキュメント情報およびXMPを保存してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()` を使用してファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void SaveInfoWithXmp(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->set_Subject(u"Aspose PDF for C++");
		pdfInfo->set_Title(u"Aspose PDF for C++");
		pdfInfo->set_Keywords(u"Aspose, PDF, C++");
		pdfInfo->set_Creator(u"Aspose Team");
		pdfInfo->SaveNewInfoWithXmp(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
