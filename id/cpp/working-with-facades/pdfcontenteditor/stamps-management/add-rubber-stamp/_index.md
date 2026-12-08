---
title: Tambahkan Stempel Karet di C++
linktitle: Tambahkan Stempel Karet
type: docs
weight: 10
url: /id/cpp/add-rubber-stamp/
description: Tambahkan Stempel Karet di C++ dengan fasad PdfContentEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Tambahkan Stempel Karet dengan Fasad PdfContentEditor
Abstract: Buat anotasi stempel karet "Approved" berwarna hijau pada halaman 1.
---

Gunakan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API asli.

## Menambahkan stempel karet

Buat anotasi stempel karet "Approved" berwarna hijau pada halaman 1.

1. Buat [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/).
1. Ikat input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Buat anotasi stempel karet dengan [PdfContentEditor::CreateRubberStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/createrubberstamp/).
1. Simpan PDF hasil dengan [PdfContentEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfcontenteditor/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/PdfContentEditor.h>
#include <drawing/color.h>
#include <drawing/rectangle.h>
#include <system/string.h>

namespace Facades::Examples::PDF_ContentEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Rectangle = System::Drawing::Rectangle;
using DrawingColor = System::Drawing::Color;

void AddRubberStamp(String inputFile, String outputFile)
{
    auto editor = MakeObject<PdfContentEditor>();

    editor->BindPdf(inputFile);
    editor->CreateRubberStamp(1, Rectangle(120, 450, 180, 60), u"Approved", u"Approved by reviewer",
                              DrawingColor::get_Green());
    editor->Save(outputFile);
}
} // namespace Facades::Examples::PDF_ContentEditor
```
