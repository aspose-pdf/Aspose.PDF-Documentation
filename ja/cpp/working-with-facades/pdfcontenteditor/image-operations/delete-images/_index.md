---
title: "C++ による PDF からの画像削除"
linktitle: "PDF からの画像削除"
type: docs
weight: 20
url: /ja/cpp/delete-images/
description: "Aspose.PDF 内の PdfContentEditor ファサードを使用した C++ による PDF からの画像削除."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditor ファサードを使用した PDF からの画像削除"
Abstract: "ページ 1 から画像インデックス 1 を削除します。"
---

このタスクには [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を使用してください。以下の例では、元の C++ コードおよび API リファレンスの手順がそのまま維持されます。

## 画像の削除

1 ページの画像インデックス 1 を削除します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) の作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/) を使用して画像を削除してください。
1. 結果の PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImage(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage(1, MakeArray<int32_t>({1}));

    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
