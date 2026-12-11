---
title: Memisahkan PDF menjadi Halaman-Halaman Tunggal dalam C++
linktitle: Memisahkan PDF menjadi Halaman-Halaman Tunggal
type: docs
weight: 30
url: /id/cpp/split-pdf-into-single-pages/
description: Memisahkan PDF menjadi Halaman-Halaman Tunggal dalam C++ dengan fasade PdfFileEditor dalam Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memisahkan PDF menjadi Halaman-Halaman Tunggal dengan Fasade PdfFileEditor
Abstract: Memisahkan PDF menjadi halaman-halaman terpisah menggunakan outputFilePattern.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Pisah PDF menjadi halaman-halaman tunggal

Memisahkan PDF menjadi halaman-halaman terpisah menggunakan outputFilePattern.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Tulis berkas halaman individu dengan [PdfFileEditor::SplitToPages()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittopages/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfIntoSinglePages(String inputFile, String outputFilePattern)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToPages(inputFile, outputFilePattern);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
