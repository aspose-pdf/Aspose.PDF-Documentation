---
title: Mengubah Ukuran Isi Halaman PDF dalam C++
linktitle: Mengubah Ukuran Isi Halaman PDF
type: docs
weight: 30
url: /id/cpp/resize-pdf-page-contents/
description: Mengubah Ukuran Isi Halaman PDF dalam C++ dengan facade PdfFileEditor di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengubah Ukuran Isi Halaman PDF dengan Facade PdfFileEditor
Abstract: Mengubah ukuran konten pada halaman 1 dan 3 menggunakan dimensi 400 dan 750. Lempar kesalahan jika ResizeContents mengembalikan nilai false. Mengubah ukuran konten pada halaman 1 dan 2 menggunakan margin berbasis persentase sebesar 10 pada setiap sisi.
---

Gunakan [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ dan langkah-langkah Referensi API aslinya.

## Ubah ukuran konten halaman PDF

Ubah ukuran konten pada halaman 1 dan 3 menggunakan dimensi 400 dan 750. Lempar kesalahan jika ResizeContents mengembalikan nilai false.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Ubah ukuran konten halaman dengan [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <stdexcept>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents(String inputFile, String outputFile)
{
    auto pdfEditor = MakeObject<PdfFileEditor>();
    if (!pdfEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 3}), 400, 750))
    {
        throw std::runtime_error("Failed to resize PDF page contents.");
    }
}
} // namespace  Facades::Examples::PDF_FileEditor
```

## Ubah ukuran konten dengan margin persentase

Ubah ukuran konten pada halaman 1 dan 2 menggunakan margin persentase sebesar 10 pada setiap sisinya.

1. Buat [PdfFileEditor](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/).
1. Ubah ukuran konten halaman dengan [PdfFileEditor::ResizeContents()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileeditor/resizecontents/).

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileEditor.h>
#include <system/array.h>
#include <system/string.h>

namespace  Facades::Examples::PDF_FileEditor
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void ResizePdfPageContents2(String inputFile, String outputFile)
{
    auto fileEditor = MakeObject<PdfFileEditor>();

    auto parameters = MakeObject<PdfFileEditor::ContentsResizeParameters>(

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10),

        PdfFileEditor::ContentsResizeValue::Percents(10),

        nullptr,

        PdfFileEditor::ContentsResizeValue::Percents(10));

    fileEditor->ResizeContents(inputFile, outputFile, MakeArray<int32_t>({1, 2}), parameters);
}
} // namespace  Facades::Examples::PDF_FileEditor
```
