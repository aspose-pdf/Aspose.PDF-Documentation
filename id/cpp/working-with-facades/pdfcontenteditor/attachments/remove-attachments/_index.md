---
title: Hapus Lampiran dalam C++
linktitle: Hapus Lampiran
type: docs
weight: 50
url: /id/cpp/remove-attachments/
description: Hapus Lampiran dalam C++ menggunakan facade PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Hapus Lampiran dengan Facade PdfContentEditor
Abstract: Hapus lampiran dokumen.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menghapus lampiran

Hapus lampiran dokumen.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Hapus lampiran dokumen dengan [PdfContentEditor::DeleteAttachments()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/deleteattachments/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void RemoveAttachments(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->DeleteAttachments();
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
