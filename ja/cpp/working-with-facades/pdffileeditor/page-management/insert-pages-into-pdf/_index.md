---
title: PDFへのページの挿入（C++）
linktitle: PDFへのページの挿入
type: docs
weight: 40
url: /ja/cpp/insert-pages-into-pdf/
description: Aspose.PDF内のPdfFileEditorファサードを使用してPDFへのページの挿入（C++）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditorファサードを使用したPDFへのページの挿入
Abstract: 入力ドキュメントの2ページ目に続く位置に、sampleFileからページ1およびページ2を挿入します。
---

このタスクには[PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## PDFへのページの挿入

入力ドキュメントの2ページ目に続く位置に、sampleFileからページ1およびページ2を挿入します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).の作成してください。
1. [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/). のソースページを挿入する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
