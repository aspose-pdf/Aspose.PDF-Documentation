---
title: Ganti Gambar dalam PDF di C++
linktitle: Ganti Gambar dalam PDF
type: docs
weight: 30
url: /id/cpp/replace-image/
description: Ganti Gambar dalam PDF di C++ dengan fasade PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Ganti Gambar dalam PDF dengan Fasade PdfContentEditor
Abstract: Ganti indeks gambar 1 pada halaman 1 dengan imageFile.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Mengganti gambar

Ganti indeks gambar 1 pada halaman 1 dengan imageFile.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ganti gambar yang dipilih dengan [PdfContentEditor::ReplaceImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/replaceimage/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ReplaceImage(String inputFile, String imageFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->ReplaceImage(1, 1, imageFile);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
