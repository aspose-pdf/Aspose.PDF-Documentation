---
title: C++ で PDF を End まで分割
linktitle: PDF を End まで分割
type: docs
weight: 40
url: /ja/cpp/split-pdf-to-end/
description: Aspose.PDF 内の PdfFileEditor ファサードを使用して、C++ で PDF を End まで分割
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを使用して PDF を End まで分割
Abstract: 2 ページ目から末尾までを新しい PDF に書き出す
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用します。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## PDF を末尾まで分割

2 ページ目から末尾までを新しい PDF に書き出します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/). で終了ページ範囲を記述する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
