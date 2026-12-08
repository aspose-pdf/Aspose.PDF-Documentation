---
title: Sisipkan Halaman ke PDF dalam C++
linktitle: Sisipkan Halaman ke PDF
type: docs
weight: 40
url: /id/cpp/insert-pages-into-pdf/
description: Sisipkan Halaman ke PDF dalam C++ dengan fasad PdfFileEditor dalam Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Sisipkan Halaman ke PDF dengan Fasad PdfFileEditor
Abstract: Sisipkan halaman 1 dan 2 dari sampleFile setelah halaman 2 pada dokumen masukan.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ asli dan langkah-langkah Referensi API.

## Memasukkan halaman ke dalam PDF

Sisipkan halaman 1 dan 2 dari sampleFile setelah halaman 2 pada dokumen masukan.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Masukkan halaman sumber dengan [PdfFileEditor::Insert()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/insert/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void InsertPagesIntoPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Insert(inputFile, 2, sampleFile, MakeArray<int32_t>({1, 2}), outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
