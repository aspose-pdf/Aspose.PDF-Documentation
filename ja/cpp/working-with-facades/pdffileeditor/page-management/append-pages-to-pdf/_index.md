---
title: PDF にページを追加する（C++）
linktitle: PDF にページを追加する
type: docs
weight: 10
url: /ja/cpp/append-pages-to-pdf/
description: Aspose.PDF 内の PdfFileEditor ファサードを使用して、PDF にページを追加する（C++）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを使用して PDF にページを追加する
Abstract: sampleFile から inputFile にページ 1 を追加する
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用します。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## PDF にページを追加する

sampleFile から inputFile にページ 1 を追加する

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/). でページを追加する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
