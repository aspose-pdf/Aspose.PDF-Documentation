---
title: "C++ でのページオフセットの取得"
linktitle: "ページオフセットの取得"
type: docs
weight: 20
url: /ja/cpp/get-page-offset/
description: "Aspose.PDF 内のPdfFileInfoファサードを使用したC++でのページオフセットの取得"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfoファサードを使用したページオフセットの取得"
Abstract: "ページ1のXおよびYオフセットをインチ単位で出力します。"
---

このタスクには[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を使用します。以下の例では、元のC++コードとAPIリファレンスの手順をそのまま保持しています。

## ページのオフセットの取得

ページ1のXおよびYオフセットをインチ単位で表示します。

1. 入力PDFのパスを使用して[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を作成してください。
1. [PdfFileInfo::GetPageXOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagexoffset/)を使用してXオフセットを読み取ってください。
1. [PdfFileInfo::GetPageYOffset()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageyoffset/)を使用してYオフセットを読み取ってください。
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()` を使用してフェイサスを閉じてください。
1. 例に示された結果または診断メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void GetPageOffsets(String inputFile)
	{
		auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
		std::cout << "Page X Offset: " << (pdfInfo->GetPageXOffset(1) / 72.0) << " inches" << std::endl;
		std::cout << "Page Y Offset: " << (pdfInfo->GetPageYOffset(1) / 72.0) << " inches" << std::endl;
		pdfInfo->Close();
	}
} // namespace Facades::Examples::PDF_FileInfo
```
