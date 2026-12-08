---
title: "サンプルをPDFにC++で追加"
linktitle: "サンプルをPDFに追加"
type: docs
weight: 40
url: /ja/cpp/add-stamp/
description: "サンプルをPDFに、Aspose.PDF内のPdfFileStampファサードを用いたC++で追加"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "サンプルをPDFにPdfFileStampファサードを用いて追加"
Abstract: "画像をサンプルにバインドし、PdfFileStampで適用する。"
---

本タスクには [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## スタンプを PDF に追加します

画像をスタンプにバインドし、PdfFileStamp を使用して適用します。

1. [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. 設定済みのスタンプを [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/) を使用して適用してください。
1. 結果の PDF を [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
