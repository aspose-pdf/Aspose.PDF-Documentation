---
title: "C++でPDFのバージョンを取得する"
linktitle: "PDFのバージョンを取得する"
type: docs
weight: 20
url: /ja/cpp/get-pdf-version/
description: "Aspose.PDF内のPdfFileInfoファサードを使用してC++でPDFのバージョンを取得する。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfFileInfoフェードを使用してPDFのバージョンを取得する"
Abstract: "PDFのバージョンを出力する。"
---

本タスクには[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## PDFのバージョンを取得

PDFのバージョンを出力

1. 入力PDFパスを使用して[PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)を作成してください。
1. [PdfFileInfo::GetPdfVersion()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpdfversion/)を使用してPDFのバージョンを読み取り
1. [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/)::`Close()`でファサードを閉じてください。
1. 例に示されている結果または診断メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_FileInfo
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetPdfVersion(String inputFile)
{
    auto pdfInfo = MakeObject<PdfFileInfo>(inputFile);
    std::cout << std::endl;
    std::cout << String(u"PDF Version: ") << pdfInfo->GetPdfVersion() << std::endl;
    pdfInfo->Close();
}
} // namespace Facades::Examples::PDF_FileInfo
```
