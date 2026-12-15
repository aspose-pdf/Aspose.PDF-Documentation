---
title: Menghapus Tindakan Buka pada C++
linktitle: Menghapus Tindakan Buka
type: docs
weight: 30
url: /id/cpp/remove-open-action/
description: Menghapus Tindakan Buka pada C++ dengan fasade PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menghapus Tindakan Buka dengan Fasade PdfContentEditor
Abstract: Menghapus tindakan pembukaan dokumen.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menghapus aksi terbuka

Menghapus tindakan pembukaan dokumen.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Hapus aksi terbuka dengan [PdfContentEditor::RemoveDocumentOpenAction()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/removedocumentopenaction/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveOpenAction(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->RemoveDocumentOpenAction();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
