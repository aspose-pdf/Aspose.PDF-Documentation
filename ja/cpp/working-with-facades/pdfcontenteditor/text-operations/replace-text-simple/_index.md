---
title: C++でのテキストの単純な置換
linktitle: テキストの単純な置換
type: docs
weight: 40
url: /ja/cpp/replace-text-simple/
description: Aspose.PDF の PdfContentEditor ファサードを使用した C++ でのテキストの単純な置換
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfContentEditor ファサードを使用したテキストの単純な置換
Abstract: ReplaceAll スコープを設定し、33 を XXXIII に置換してその後に半角スペースを挿入します。
---

このタスクには [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用します。以下の例では、元の C++ コードと API リファレンスの手順をそのまま保持しています。

## テキストの単純な置換

ReplaceAll スコープを設定し、33 を XXXIII に置換してその後に半角スペースを挿入します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). でバインドする
1. 一致するテキストを [PdfContentEditor::ReplaceText()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replacetext/). で置換してください。
1. 生成された PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <Aspose.PDF.Cpp/Facades/ReplaceTextStrategy.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ReplaceTextSimple(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->get_ReplaceTextStrategy()->set_ReplaceScope(ReplaceTextStrategy::Scope::ReplaceAll);
    editor->ReplaceText(u"33", u"XXXIII ");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
