---
title: PDF でページ改行を追加（C++）
linktitle: PDF でページ改行を追加
type: docs
weight: 20
url: /ja/cpp/add-page-breaks-in-pdf/
description: Aspose.PDF 内の PdfFileEditor ファサードを使用して、PDF でページ改行を追加（C++）
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを使用して PDF でページ改行を追加
Abstract: ページ1の400で指定された位置にページ改行を挿入
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用してください。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま維持しています。

## PDF でページ改行を追加

ページ1の400で指定された位置にページ改行を挿入

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::AddPageBreak()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/addpagebreak/).で改ページを挿入する

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddPageBreaksInPdf(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->AddPageBreak(
        inputFile, outputFile,
        MakeArray<SharedPtr<PdfFileEditor::PageBreak>>({MakeObject<PdfFileEditor::PageBreak>(1, 400)}));
}
} // namespace  Facades::Examples::PDF_FileEditor
```
