---
title: C++でPDF ビューア設定を取得する
linktitle: PDF ビューア設定を取得する
type: docs
weight: 20
url: /ja/cpp/get-viewer-preferences/
description: Aspose.PDF のPdfContentEditor ファサードを使用してC++でPDF ビューア設定を取得する
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfContentEditor ファサードを使用してPDF ビューア設定を取得する
Abstract: 現在のビューア設定フラグを出力する。
---

このタスクには[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## ビューア設定の取得

現在のビューア設定フラグを出力する。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/). でビューワーフラグを読み取ってください。
1. 例に表示されている結果または診断メッセージを出力してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
