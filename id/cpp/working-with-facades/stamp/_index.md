---
title: Konfigurasikan stempel gambar dan teks PDF di C++
linktitle: Kelas Stempel
type: docs
weight: 150
url: /id/cpp/stamp-class/
description: Buat stempel gambar, halaman PDF, dan stempel teks dengan penempatan, rotasi, transparansi, serta pemilihan halaman menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Konfigurasikan dan Terapkan Objek Stempel PDF di C++
Abstract: Gunakan fасade Stempel dengan PdfFileStamp untuk menerapkan gambar, halaman PDF, dan teks terformat. Contoh-contoh tersebut mengonfigurasi asal, ukuran, rotasi, penempatan latar belakang, tingkat opasitas, dan halaman target.
---

Gunakan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) untuk membuat stempel gambar, halaman PDF, dan teks dengan penempatan, rotasi, transparansi, dan pemilihan halaman.

Contoh-contoh ini menggunakan Aspose::Pdf::Facades::Stamp. Sediakan file gambar atau PDF yang diperlukan; contoh halaman PDF menggunakan halaman 1 dari sumber tanda tangan.

Potongan kode adalah fungsi contoh independen dengan includes SDK-nya dan contoh namespace. Konfigurasikan Aspose.PDF for C++, sediakan sumber daya masukan yang dirujuk oleh contoh, dan pilih jalur keluaran yang dapat ditulis. Contoh-contoh tersebut mempertahankan nama field sumber, indeks halaman, koordinat, dan opsi.

## Alur kerja cap

- [Tambahkan stempel gambar latar belakang](#add-background-image-stamp)
- [Tambahkan stempel gambar](#add-image-stamp)
- [Tambahkan halaman PDF sebagai stempel](#add-pdf-page-as-stamp)
- [Tambahkan stempel berputar ke PDF](#add-rotating-stamp-to-pdf)
- [Menambahkan stempel pada halaman tertentu](#add-stamp-to-specific-pages)
- [Tambahkan stempel teks dengan keadaan teks](#add-text-stamp-with-text-state)

## Menambahkan stempel gambar latar belakang {#add-background-image-stamp}

Terapkan stempel gambar di belakang konten halaman dengan opacity 0,35, rotasi 45 derajat, ukuran 160 x 80, dan asal (200, 300).

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Kaitkan gambar stempel dengan [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Set adalah latar belakang melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur opasitas melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur kualitas melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur rotasi melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Tetapkan dimensi stempel gambar dengan [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Atur penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Terapkan cap yang dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan PDF yang dihasilkan dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
	using namespace System;
	using namespace Aspose::Pdf::Facades;

	void AddBackgroundImageStamp(String inputFile, String imageFile, String outputFile)
	{
		auto pdfStamper = MakeObject<PdfFileStamp>();
		pdfStamper->BindPdf(inputFile);
		auto stamp = MakeObject<Stamp>();
		stamp->BindImage(imageFile);
		stamp->set_IsBackground(true);
		stamp->set_Opacity(0.35f);
		stamp->set_Quality(90);
		stamp->set_Rotation(45.0f);
		stamp->SetImageSize(160, 80);
		stamp->SetOrigin(200, 300);
		pdfStamper->AddStamp(stamp);
		pdfStamper->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_Stamp
```

## Menambahkan stempel gambar {#add-image-stamp}

Terapkan stempel gambar dengan ID 1 di (36, 520).

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Kaitkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ikatkan gambar stempel dengan [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Set stamp id through [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) using the example values.
1. Tata letak stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Terapkan stempel yang telah dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. hasil PDF.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddImageStamp(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_StampId(1);
    stamp->SetOrigin(36, 520);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Menambahkan halaman PDF sebagai stempel {#add-pdf-page-as-stamp}

Gunakan halaman 1 dari stampPdf sebagai stempel pada halaman 1 PDF di (36, 250).

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Menghubungkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ikatkan halaman sumber PDF dengan [Stamp::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindpdf/).
1. Atur nomor halaman melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Terapkan stempel yang dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`. PDF yang dihasilkan.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddPdfPageAsStamp(String inputFile, String stampPdf, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindPdf(stampPdf, 1);
    stamp->set_PageNumber(1);
    stamp->SetOrigin(36, 250);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Menambahkan stempel berputar ke PDF {#add-rotating-stamp-to-pdf}

Tempatkan stempel gambar berukuran 100 kali 100 pada halaman 1 pada lebar dan tinggi setengah halaman, lalu putar sebesar 90 derajat.

1. Buat [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) dan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/).
1. Ikat gambar stempel dengan [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Set adalah latar belakang melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur halaman melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur rotasi melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Atur penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Baca lebar halaman dengan [PdfFileInfo::GetPageWidth()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpagewidth/).
1. Baca tinggi halaman dengan [PdfFileInfo::GetPageHeight()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/getpageheight/).
1. Atur dimensi stempel gambar dengan [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Tautkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Terapkan stempel yang telah dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan PDF yang dihasilkan dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddRotatingStampToPdf(String inputFile, String imageFile, String outputFile)
{
    auto fileInfo = MakeObject<PdfFileInfo>(inputFile);

    auto stamp = MakeObject<Stamp>();

    stamp->BindImage(imageFile);

    stamp->set_IsBackground(false);

    stamp->set_Pages(MakeArray<int32_t>({1}));

    stamp->set_Rotation(90);

    stamp->SetOrigin(fileInfo->GetPageWidth(1) / 2, fileInfo->GetPageHeight(1) / 2);

    stamp->SetImageSize(100, 100);

    auto stamper = MakeObject<PdfFileStamp>();

    stamper->BindPdf(inputFile);

    stamper->AddStamp(stamp);
    stamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Menambahkan stempel ke halaman tertentu {#add-stamp-to-specific-pages}

Batasi stempel gambar hanya pada halaman 1 dengan ukuran 120 x 60 dan titik awal (400, 40).

1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Tautkan masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Kaitkan gambar stempel dengan [Stamp::BindImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindimage/).
1. Set pages melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Setel penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Atur dimensi stempel gambar dengan [Stamp::SetImageSize()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setimagesize/).
1. Terapkan stempel yang dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan PDF yang dihasilkan dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <system/array.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddStampToSpecificPages(String inputFile, String imageFile, String outputFile)
{
    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindImage(imageFile);
    stamp->set_Pages(MakeArray<int32_t>({1}));
    stamp->SetOrigin(400, 40);
    stamp->SetImageSize(120, 60);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```

## Menambahkan stempel teks dengan keadaan teks {#add-text-stamp-with-text-state}

Ikatkan teks persetujuan yang diformat dan TextState ke stempel dan terapkan di (36, 700) dengan rotasi 15 derajat.

1. Buat konten dan pemformatan teks dengan [FormattedText](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/formattedtext/).
1. Konfigurasi tampilan teks melalui [TextState](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textstate/).
1. Buat [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/) dan [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/).
1. Pasangkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Ikatkan teks stempel yang diformat dengan [Stamp::BindLogo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindlogo/).
1. Atur gaya teks stempel dengan [Stamp::BindTextState()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/bindtextstate/).
1. Atur penempatan stempel dengan [Stamp::SetOrigin()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/setorigin/).
1. Atur rotasi melalui [Stamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/stamp/) menggunakan nilai contoh.
1. Terapkan stempel yang dikonfigurasi dengan [PdfFileStamp::AddStamp()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/addstamp/).
1. Simpan PDF hasil dengan [PdfFileStamp](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilestamp/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Facades/EncodingType.h>
#include <Aspose.PDF.Cpp/Facades/FontStyle.h>
#include <Aspose.PDF.Cpp/Facades/FormattedText.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileStamp.h>
#include <Aspose.PDF.Cpp/Facades/Stamp.h>
#include <Aspose.PDF.Cpp/Text/FontStyles.h>
#include <Aspose.PDF.Cpp/Text/TextState.h>
#include <drawing/color.h>
#include <system/string.h>

namespace Facades::Examples::PDF_Stamp
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;
using namespace Aspose::Pdf::Text;
using Stamp = Aspose::Pdf::Facades::Stamp;

void AddTextStampWithTextState(String inputFile, String outputFile)
{
    auto text = MakeObject<FormattedText>(u"Approved by signing workflow", System::Drawing::Color::get_Blue(),
                                          System::Drawing::Color::get_LightGray(), FontStyle::HelveticaBold,
                                          EncodingType::Winansi, true, 14);
    auto textState = MakeObject<TextState>();
    textState->set_ForegroundColor(Aspose::Pdf::Color::get_DarkBlue());
    textState->set_FontSize(16);
    textState->set_FontStyle(FontStyles::Bold);

    auto pdfStamper = MakeObject<PdfFileStamp>();
    pdfStamper->BindPdf(inputFile);
    auto stamp = MakeObject<Stamp>();
    stamp->BindLogo(text);
    stamp->BindTextState(textState);
    stamp->SetOrigin(36, 700);
    stamp->set_Rotation(15.0f);
    pdfStamper->AddStamp(stamp);
    pdfStamper->Save(outputFile);
}
} // namespace Facades::Examples::PDF_Stamp
```
