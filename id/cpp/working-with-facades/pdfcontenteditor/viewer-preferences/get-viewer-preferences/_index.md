---
title: Dapatkan Preferensi Penampil PDF di C++
linktitle: Dapatkan Preferensi Penampil PDF
type: docs
weight: 20
url: /id/cpp/get-viewer-preferences/
description: Dapatkan Preferensi Penampil PDF di C++ dengan facades PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Dapatkan Preferensi Penampil PDF dengan Facade PdfContentEditor
Abstract: Cetak tanda preferensi penampil saat ini.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Mendapatkan preferensi penampil

Cetak tanda preferensi penampil saat ini.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca flag penampil dengan [PdfContentEditor::GetViewerPreference()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/getviewerpreference/).
1. Cetak hasil atau pesan diagnostik yang ditampilkan dalam contoh.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <iostream>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetViewerPreferences(String inputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    std::cout << "Current viewer preference: " << editor->GetViewerPreference() << std::endl;
}
} // namespace Facades::Examples::PDF_ContentEditor
```
