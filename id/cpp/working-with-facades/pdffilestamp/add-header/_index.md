---
title: Tambahkan Header ke PDF di C++
linktitle: Tambahkan Header ke PDF
type: docs
weight: 20
url: /id/cpp/add-header/
description: Tambahkan Header ke PDF di C++ menggunakan fasad PdfFileStamp di Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Tambahkan Header ke PDF dengan Fasad PdfFileStamp
Abstract: Tambahkan header Helvetica 12-point berwarna biru menggunakan nilai margin 20. Tambahkan header gambar dari aliran file dengan nilai margin 20. Tambahkan Sample Header sebagai teks terformat dengan nilai margin 20.
---

Gunakan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) untuk tugas ini. Contoh-contoh di bawah ini mempertahankan kode C++ asli dan langkah-langkah Referensi API.

## Menambahkan header dengan margin

Tambahkan header Helvetica ukuran 12 poin berwarna biru dengan nilai margin 20.

1. Buat konten dan pemformatan teks menggunakan [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Hubungkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tambahkan header dengan [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/).
1. Simpan PDF hasil dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using DrawingColor = System::Drawing::Color;

void AddHeaderWithMargins(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto text = MakeObject<FormattedText>(u"Sample Header", DrawingColor::get_Blue(), FontStyle::Helvetica,
                                          EncodingType::Winansi, true, 12.0f);
    pdfStamper->AddHeader(text, 20, 20, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## Menambahkan header gambar

Tambahkan header gambar dari stream file dengan nilai margin 20.

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tambahkan header dengan [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/).
1. Simpan PDF hasil dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddImageHeader(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    auto imageStream = System::IO::File::OpenRead(imageFile);

    pdfStamper->BindPdf(inputFile);
    pdfStamper->AddHeader(imageStream, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```

## Menambahkan header teks

Tambahkan Header Contoh sebagai teks yang diformat dengan nilai margin 20.

1. Buat konten dan pemformatan teks menggunakan [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tambahkan header dengan [PdfFileStamp::AddHeader()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addheader/).
1. Simpan PDF yang dihasilkan dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_FileStamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void AddTextHeader(String inputFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto text = MakeObject<FormattedText>(u"Sample Header");
    pdfStamper->AddHeader(text, 20);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_FileStamp
```
