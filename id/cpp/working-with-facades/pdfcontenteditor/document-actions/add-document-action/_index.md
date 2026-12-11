---
title: Menambahkan Aksi Dokumen di C++
linktitle: Menambahkan Aksi Dokumen
type: docs
weight: 20
url: /id/cpp/add-document-action/
description: Menambahkan Aksi Dokumen di C++ dengan facade PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menambahkan Aksi Dokumen dengan Facade PdfContentEditor
Abstract: Tetapkan skrip peringatan ke aksi tambahan pembukaan dokumen.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menambahkan tindakan dokumen

Tetapkan skrip peringatan ke aksi tambahan pembukaan dokumen.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tetapkan tindakan dokumen dengan [PdfContentEditor::AddDocumentAdditionalAction()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/adddocumentadditionalaction/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddDocumentAction(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->AddDocumentAdditionalAction(PdfContentEditor::DocumentOpen,
                                        u"app.alert('Document opened with PdfContentEditor action');");
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
