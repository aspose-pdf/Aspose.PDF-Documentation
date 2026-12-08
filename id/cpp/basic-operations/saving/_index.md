---
title: Menyimpan dokumen PDF secara programatik
linktitle: Menyimpan PDF
type: docs
weight: 30
url: /id/cpp/save-pdf-document/
description: Menyimpan dokumen PDF dalam C++ ke file atau stream, serta mengonversi dokumen ke PDF/A-3u menggunakan Aspose.PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menyimpan PDF ke File atau Stream dan Mengonversi ke PDF/A dalam C++
Abstract: Pelajari cara menyimpan perubahan dokumen PDF ke file atau stream menggunakan Aspose.PDF for C++. Contoh terpisah mengonversi dan menyimpan dokumen sebagai PDF/A-3u.
---

Gunakan [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) untuk menyimpan perubahan ke PDF.

## Menyimpan PDF ke dalam berkas

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman kosong dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Simpan dokumen yang telah dimodifikasi ke jalur keluaran dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;



//Save PDF document
void SaveDocument(String path_infile, String path_outfile)
{
    // String for path name
    auto document = MakeObject<Document>(path_infile);
    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();
    document->Save(path_outfile);
}
```

## Menyimpan PDF ke dalam aliran

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman kosong dengan [PageCollection::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/add/).
1. Buka aliran file yang dapat ditulis dengan [System::IO::File::OpenWrite()](https://reference.aspose.com/pdf/cpp/system.io/file/).
1. Kirimkan aliran ke [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/io/file.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;


//Save PDF document to stream

void SaveDocumentStream(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);

    // make some manipation, i.g add new empty page
    document->get_Pages()->Add();

    auto fileStream = System::IO::File::OpenWrite(path_outfile);
    document->Save(fileStream);
}
```

## Mengonversi dan simpan sebagai PDF/A-3u

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfFormatConversionOptions](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformatconversionoptions/) dengan [PdfFormat::PDF_A_3U](https://reference.aspose.com/pdf/cpp/aspose.pdf/pdfformat/).
1. Konversikan dokumen dengan [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/).
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/IO/ConvertStrategies/PdfFormat.h>
#include <Aspose.PDF.Cpp/PdfFormatConversionOptions.h>


using namespace System;

using namespace System;
using namespace Aspose::Pdf;


// Save PDF/A or PDF/X format

void SaveDocumentAsPDFx(String path_infile, String path_outfile)
{
    auto document = MakeObject<Document>(path_infile);
    auto options = MakeObject<PdfFormatConversionOptions>(Aspose::Pdf::PdfFormat::PDF_A_3U);
    document->Convert(options);
    document->Save(path_outfile);
}
```
