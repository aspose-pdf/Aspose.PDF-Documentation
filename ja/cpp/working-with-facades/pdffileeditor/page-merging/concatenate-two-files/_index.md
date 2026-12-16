---
title: C++でPDFファイルを2つ連結する
linktitle: PDFファイルを2つ連結する
type: docs
weight: 60
url: /ja/cpp/concatenate-two-files/
description: C++でAspose.PDFのPdfFileEditorファサードを使用してPDFファイルを2つ連結する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditorファサードを使用してPDFファイルを2つ連結する
Abstract: 最初に入力ファイルfirstInputFileを、次にsecondInputFileをその順序で連結する。
---

このタスクには[PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## PDFドキュメントをマージする

最初に入力ファイルfirstInputFileを、次にsecondInputFileをその順序で連結する。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).を作成してください。
1. [PdfFileEditor::Concatenate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/concatenate/). で入力ファイルを統合する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void MergePdfDocuments(String firstInputFile, String secondInputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Concatenate(MakeArray<String>({firstInputFile, secondInputFile}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
