---
title: "C++でPDFからすべての画像を削除"
linktitle: "PDFからすべての画像を削除"
type: docs
weight: 10
url: /ja/cpp/delete-all-images/
description: "C++でAspose.PDF内のPdfContentEditorファサードを使用してPDFからすべての画像を削除"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "PdfContentEditorファサードを使用してPDFからすべての画像を削除"
Abstract: "引数なしでDeleteImage()を呼び出し、バインドされたPDFから画像を削除する"
---

[PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) をこのタスクに使用します。以下の例では、元の C++ コードと API リファレンスの手順をそのまま保持しています。

## 画像の削除

引数なしで DeleteImage() を呼び出し、バインドされた PDF から画像を削除します。

1. [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) を作成してください。
1. PDF の入力を [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/) にバインドします。
1. [PdfContentEditor::DeleteImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteimage/) を使用して画像を削除してください。
1. 結果の PDF を [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()` として保存してください。

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DeleteImages(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteImage();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
