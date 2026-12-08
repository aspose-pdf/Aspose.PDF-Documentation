---
title: C++で movie アノテーションを追加する
linktitle: movie アノテーションを追加する
type: docs
weight: 10
url: /ja/cpp/add-movie-annotation/
description: Aspose.PDF の PdfContentEditor ファサードを使用して C++ で movie アノテーションを追加する。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfContentEditor ファサードを使用して movie アノテーションを追加する
Abstract: movieFile と指定された表示矩形を使用して、ページ 1 に movie アノテーションを作成します。
---

このタスクには [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順をそのまま残しています。

## movie アノテーションの追加

movieFile と指定された表示矩形を使用して、ページ 1 に movie アノテーションを作成します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/). を作成してください。
1. PDF 入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/). にバインドする
1. [PdfContentEditor::CreateMovie()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createmovie/). を使用して映画のアノテーションを作成してください。
1. 結果の PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`. で保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;

void AddMovieAnnotation(String inputFile, String movieFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateMovie(Rectangle(80, 500, 220, 120), movieFile, 1);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
