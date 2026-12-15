---
title: Menambahkan Halaman ke PDF dalam C++
linktitle: Menambahkan Halaman ke PDF
type: docs
weight: 10
url: /id/cpp/append-pages-to-pdf/
description: Menambahkan Halaman ke PDF dalam C++ dengan facade PdfFileEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menambahkan Halaman ke PDF dengan Facade PdfFileEditor
Abstract: Tambahkan halaman 1 dari sampleFile ke inputFile.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Tambahkan halaman ke PDF

Tambahkan halaman 1 dari sampleFile ke inputFile.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Tambahkan halaman dengan [PdfFileEditor::Append()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/append/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AppendPagesToPdf(String inputFile, String sampleFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    pdfEditor->Append(inputFile, MakeArray<String>({sampleFile}), 1, 1, outputFile);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
