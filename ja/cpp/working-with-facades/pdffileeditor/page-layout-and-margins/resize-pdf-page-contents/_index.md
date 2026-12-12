---
title: C++でのPDF ページ コンテンツのリサイズ
linktitle: PDF ページ コンテンツのリサイズ
type: docs
weight: 30
url: /ja/cpp/resize-pdf-page-contents/
description: PDF ページ コンテンツをAspose.PDF 内のPdfFileEditor ファサードを用いてC++でリサイズします。
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: PdfFileEditor ファサードを用いたPDF ページ コンテンツのリサイズ
Abstract: ページ1および3のコンテンツを、寸法400および750を使用してリサイズします。ResizeContentsがfalseを返した場合はエラーをスローします。ページ1および2のコンテンツを、各側面に10のパーセンテージベースのマージンを使用してリサイズします。
---

このタスクには[PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/)を使用します。以下の例では、元のC++コードおよびAPIリファレンスの手順をそのまま保持しています。

## PDF ページ コンテンツのリサイズ

ページ1および3のコンテンツを、寸法400および750を使用してリサイズします。ResizeContentsがfalseを返した場合はエラーをスローします。

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). の作成してください。
1. [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/). を使用してページのコンテンツをリサイズ

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## パーセンテージ単位の余白を使用してコンテンツをリサイズ

各辺に10%のパーセンテージベースの余白を使用して、ページ1およびページ2のコンテンツをリサイズ

1. [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/). の作成してください。
1. [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/). を使用してページのコンテンツをリサイズ

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
