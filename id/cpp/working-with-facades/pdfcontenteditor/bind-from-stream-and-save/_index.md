---
title: Mengikat PDF Stream dan Menyimpannya dalam C++
linktitle: Mengikat PDF Stream dan Menyimpannya
type: docs
weight: 10
url: /id/cpp/bind-from-stream-and-save/
description: Mengikat PDF Stream dan Menyimpannya dalam C++ dengan fасade PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengikat PDF Stream dan Menyimpannya dengan Fасade PdfContentEditor
Abstract: Mengikat editor ke PDF input stream dan menyimpannya ke outputFile.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Taut dari aliran dan simpan

Mengikat editor ke PDF input stream dan menyimpannya ke outputFile.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Taut masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void BindFromStreamAndSave(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();
    auto inputStream = System::IO::File::OpenRead(inputFile);

    editor->BindPdf(inputStream);
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
