---
title: Menambahkan Anotasi Garis di C++
linktitle: Menambahkan Anotasi Garis
type: docs
weight: 30
url: /id/cpp/add-line-annotation/
description: Menambahkan Anotasi Garis di C++ dengan fasad PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menambahkan Anotasi Garis dengan Fasad PdfContentEditor
Abstract: Membuat anotasi garis merah di halaman 1 dengan titik-titik ujung, batas, dan pengaturan akhir garis yang ditentukan.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini tetap mempertahankan kode C++ dan langkah-langkah Referensi API aslinya.

## Menambahkan anotasi garis

Membuat anotasi garis merah di halaman 1 dengan titik-titik ujung, batas, dan pengaturan akhir garis yang ditentukan.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Hubungkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat anotasi garis dengan [PdfContentEditor::CreateLine()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createline/).
1. Simpan PDF yang dihasilkan dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/color.h>
#include <drawing/rectangle.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;
using DrawingColor = System::Drawing::Color;

void AddLineAnnotation(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateLine(Rectangle(100, 100, 200, 200), u"This is line annotation", 100, 100, 200, 200, 1, 1,
                       DrawingColor::get_Red(), u"Solid", MakeArray<int32_t>({3, 2}), MakeArray<String>({u"Square"}));
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
