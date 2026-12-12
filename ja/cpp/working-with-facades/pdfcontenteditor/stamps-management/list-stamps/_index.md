---
title: "C++におけるリストスタンプ"
linktitle: "リストスタンプ"
type: docs
weight: 70
url: /ja/cpp/list-stamps/
description: "Aspose.PDFにおけるPdfContentEditorファサードを用いたC++でのリストスタンプ"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditorファサードを用いたリストスタンプ"
Abstract: "ページ1で返されたスタンプの数を出力する。"
---

このタスクには [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま保持しています。

## スタンプの一覧を表示します

ページ1について返されたスタンプの数を出力します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [PdfContentEditor::GetStamps()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getstamps/) を使用してページのスタンプ情報を読み取ってください。
1. 例示された結果または診断メッセージを表示してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/StampInfo.h>
#include <drawing/image.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ListStamps(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    auto stamps = editor->GetStamps(1);
    std::cout << "Stamps on page 1: " << stamps->get_Length() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
