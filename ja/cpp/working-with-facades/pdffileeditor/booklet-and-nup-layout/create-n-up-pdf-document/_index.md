---
title: N-Up PDF ドキュメントを C++ で作成する
linktitle: N-Up PDF ドキュメントを作成する
type: docs
weight: 10
url: /ja/cpp/create-n-up-pdf-document/
description: Aspose.PDF 内の PdfFileEditor ファサードを用いて、C++ で N-Up PDF ドキュメントを作成する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを用いて N-Up PDF ドキュメントを作成する
Abstract: 2 行 × 2 列のレイアウトを使用して N-Up 出力を作成します。2 行 × 2 列の N-Up ドキュメントを作成し、MakeNUp が false を返した場合はエラーメッセージを出力します。
---

このタスクには [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順がそのまま保持されています。

## N-Up PDF ドキュメントの作成

2 行 × 2 列のレイアウトを使用して N-Up 出力を作成します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/). を使用して N-up 出力を生成してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void CreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    nupMaker->MakeNUp(inputFile, outputFile, 2, 2);
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## PDF ドキュメントの N-up 作成を試行

2 行 2 列の N-up ドキュメントを作成し、MakeNUp が false を返した場合はエラーメッセージを出力します。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). を作成してください。
1. [PdfFileEditor::MakeNUp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/makenup/). を使用して N-up 出力を生成してください。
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

void TryCreateNupPdfDocument(String inputFile, String outputFile)
{
    auto nupMaker = MakeObject<PdfFileEditor>();
    if (!nupMaker->MakeNUp(inputFile, outputFile, 2, 2))
    {
        std::cout << "Failed to create N-Up PDF document." << std::endl;
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```
