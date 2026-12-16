---
title: PDF ブックレットを C++ で作成
linktitle: PDF ブックレットを作成
type: docs
weight: 20
url: /ja/cpp/create-pdf-booklet/
description: Aspose.PDF 内の PdfFileEditor ファサードを使用して、PDF ブックレットを C++ で作成
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを使用して PDF ブックレットを作成
Abstract: デフォルトの MakeBooklet オーバーロードを使用してブックレット出力を作成します。MakeBooklet が false を返した場合はブックレットを作成し、失敗メッセージを表示します。
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用します。以下の例では、元の C++ コードおよび API リファレンス手順をそのまま保持しています。

## PDF ブックレットを作成

デフォルトの MakeBooklet オーバーロードを使用してブックレット出力を作成します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). の作成してください。
1. [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/). を使用した小冊子出力の生成してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    bookletMaker->MakeBooklet(inputFile, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## PDF 小冊子の作成を試みる

小冊子を作成し、MakeBooklet が false を返した場合は失敗メッセージを出力します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). の作成してください。
1. [PdfFileEditor::MakeBooklet()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makebooklet/). を使用した小冊子出力の生成してください。
1. 例に示されている結果または診断メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <iostream>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void TryCreatePdfBooklet(String inputFile, String outputFile)
{
    auto bookletMaker = MakeObject<PdfFileEditor>();
    if (!bookletMaker->MakeBooklet(inputFile, outputFile))
    {
        std::cout << "Failed to create booklet." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
