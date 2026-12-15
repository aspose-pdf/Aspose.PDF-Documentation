---
title: Memotong PDF hingga Akhir dalam C++
linktitle: Memotong PDF hingga Akhir
type: docs
weight: 40
url: /id/cpp/split-pdf-to-end/
description: Memotong PDF hingga Akhir dalam C++ dengan fасаde PdfFileEditor dalam Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Memotong PDF hingga Akhir dengan Facade PdfFileEditor
Abstract: Menulis halaman dari halaman 2 hingga akhir ke PDF baru.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Memisahkan PDF hingga akhir

Menulis halaman dari halaman 2 hingga akhir ke PDF baru.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Tulis rentang halaman akhir dengan [PdfFileEditor::SplitToEnd()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/splittoend/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void SplitPdfToEnd(String inputFile, String outputFile)
{
    auto pdfFileEditor = MakeObject<PdfFileEditor>();
    pdfFileEditor->SplitToEnd(inputFile, 2, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
