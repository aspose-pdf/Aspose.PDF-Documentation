---
title: PDF を C++ の冒頭から分割
linktitle: PDF を冒頭から分割
type: docs
weight: 10
url: /ja/cpp/split-pdf-from-beginning/
description: PdfFileEditor ファサードを用いて、Aspose.PDF 内の C++ で、PDF を冒頭から分割。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを用いて、PDF を冒頭から分割。
Abstract: 最初の3ページを新しい PDF に書き込む。
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用します。以下の例では、元の C++ のコードおよび API リファレンスの手順が保持されます。

## PDF を冒頭から分割

最初の3ページを新しい PDF に書き込む。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::SplitFromFirst()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splitfromfirst/). を使用して最初のページ範囲を記述する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfFromBeginning(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitFromFirst(inputFile, 3, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
