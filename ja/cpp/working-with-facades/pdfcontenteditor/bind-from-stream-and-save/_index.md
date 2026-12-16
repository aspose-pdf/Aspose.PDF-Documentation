---
title: "PDF ストリームをバインドし、C++ で保存"
linktitle: "PDF ストリームをバインドし、保存"
type: docs
weight: 10
url: /ja/cpp/bind-from-stream-and-save/
description: "Aspose.PDF 内の PdfContentEditor ファサードを使用して、PDF ストリームをバインドし、C++ で保存"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor ファサードを使用して PDF ストリームをバインドし、保存"
Abstract: "エディタを PDF 入力ストリームにバインドし、それを outputFile に保存"
---

このタスクには[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## ストリームからのバインドと保存

エディターをPDF入力ストリームにバインドし、それをoutputFileに保存します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)の作成してください。
1. PDF入力を[Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/)にバインドします。
1. 結果のPDFを[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void BindFromStreamAndSave(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    auto inputStream = System::IO::File::OpenRead(inputFile);

    editor->BindPdf(inputStream);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
