---
title: "C++ で PDF のメタデータをクリア"
linktitle: "PDF のメタデータをクリア"
type: docs
weight: 10
url: /ja/cpp/clear-pdf-metadata/
description: "C++ で Aspose.PDF 内の PdfFileInfo ファサードを使用して PDF のメタデータをクリア"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfo ファサードを使用して PDF のメタデータをクリア"
Abstract: "ドキュメント情報をクリアし、出力を保存して PdfFileInfo を閉じる。"
---

このタスクには [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## PDF のメタデータをクリアします

ドキュメント情報をクリアし、出力を保存して、PdfFileInfo を閉じます。

1. 入力 PDF のパスを使用して [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) を作成してください。
1. [PdfFileInfo::ClearInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/clearinfo/) を使用してドキュメント情報をクリアします。
1. 結果の PDF を [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Save()` を使用して保存してください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`でファサードを閉じてください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void ClearPdfMetadata(String inputFile, String outputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		pdfInfo->ClearInfo();
		pdfInfo->Save(outputFile);
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
