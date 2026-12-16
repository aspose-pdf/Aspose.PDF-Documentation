---
title: Kelola metadata PDF XMP di C++
linktitle: Kelas PdfXmpMetadata
type: docs
weight: 130
url: /id/cpp/pdfxmpmetadata-class/
description: Tambah, perbarui, hapus, dan baca properti XMP serta daftarkan ruang nama metadata khusus menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca dan Sesuaikan Properti PDF XMP di C++
Abstract: Gunakan PdfXmpMetadata untuk menulis properti XMP standar dan khusus serta mendaftarkan ruang nama. Contoh pendukung membaca properti yang diharapkan dan menulis laporan teks.
---

Gunakan [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/) untuk menambah, memperbarui, menghapus, dan membaca properti XMP serta mendaftarkan ruang nama metadata khusus.

Contoh baca mengharapkan kunci standar dan kunci khusus yang ditulis oleh AddXmpMetadata. outputFile-nya adalah laporan teks, bukan PDF yang telah dimodifikasi.

Kode potongan merupakan fungsi contoh mandiri dengan include SDK dan namespace contoh masing-masing. Konfigurasikan Aspose.PDF for C++, siapkan sumber daya masukan yang disebutkan dalam contoh, dan pilih jalur keluaran yang dapat ditulis. Contoh-contoh tersebut mempertahankan nama bidang sumber, indeks halaman, koordinat, serta opsi-opsi yang relevan.

## Alur kerja PdfXmpMetadata

- [Menambahkan metadata XMP](#add-xmp-metadata)
- [Mendapatkan metadata XMP](#get-xmp-metadata)

## Menambahkan metadata XMP {#add-xmp-metadata}

Setel stempel waktu standar dan alat pembuat, hapus ModifyDate, serta daftarkan dan perbarui properti khusus.

1. Buat [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Kaitkan input PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Tambahkan properti XMP dengan [PdfXmpMetadata::Add()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/add/).
1. Hapus properti XMP dengan [PdfXmpMetadata::Remove()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/remove/).
1. Daftarkan namespace khusus dengan [PdfXmpMetadata::RegisterNamespaceURI()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/registernamespaceuri/).
1. Perbarui nilai metadata dengan [PdfXmpMetadata::idx_set()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_set/).
1. Simpan PDF hasil dengan [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/)::`Save()`.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <system/date_time_offset.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
	using namespace System;
	using namespace Aspose::Pdf;
	using namespace Aspose::Pdf::Facades;

	void AddXmpMetadata(String inputFile, String outputFile)
	{
		auto xmp = MakeObject<PdfXmpMetadata>();
		xmp->BindPdf(inputFile);
		auto timestamp = MakeObject<XmpValue>(DateTimeOffset::get_UtcNow().ToString(u"o"));
		xmp->Add(DefaultMetadataProperties::CreateDate, timestamp);
		xmp->Add(DefaultMetadataProperties::MetadataDate, timestamp);
		xmp->Add(DefaultMetadataProperties::CreatorTool, MakeObject<XmpValue>(u"Creator tool name"));
		xmp->Remove(DefaultMetadataProperties::ModifyDate);
		xmp->RegisterNamespaceURI(u"customNamespace", u"http://www.customNameSpaces.com/ns/");
		xmp->Add(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue"));
		xmp->idx_set(u"customNamespace:UserPropertyName", MakeObject<XmpValue>(u"UserPropertyValue2"));
		xmp->Save(outputFile);
	}
} // namespace Facades::Examples::PDF_XmpMetaData
```

## Mendapatkan metadata XMP {#get-xmp-metadata}

Baca kunci XMP standar dan kustom yang diharapkan, cetak kunci tersebut, dan tulis laporan teks.

1. Buat [PdfXmpMetadata](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/).
1. Ikat masukan PDF dengan [Facade::BindPdf()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/facade/bindpdf/).
1. Baca nilai metadata dengan [PdfXmpMetadata::idx_get()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdfxmpmetadata/idx_get/).
1. Tulis nilai-nilai yang telah dikumpulkan ke dalam file teks output.

```cpp
#include <Aspose.PDF.Cpp/Data/XMP/XmpValue.h>
#include <Aspose.PDF.Cpp/Facades/DefaultMetadataProperties.h>
#include <Aspose.PDF.Cpp/Facades/PdfXmpMetadata.h>
#include <iostream>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/string.h>

namespace Facades::Examples::PDF_XmpMetaData
{
using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void GetXmpMetadata(String inputFile, String outputFile)
{
    auto xmp = MakeObject<PdfXmpMetadata>();
    xmp->BindPdf(inputFile);
    String report;
    for (auto key : {DefaultMetadataProperties::CreateDate, DefaultMetadataProperties::MetadataDate,
                     DefaultMetadataProperties::CreatorTool})
        report += xmp->idx_get(key)->ToString() + u"\n";
    report += xmp->idx_get(u"customNamespace:UserPropertyName")->ToString() + u"\n";
    std::cout << report << std::endl;
    System::IO::File::WriteAllText(outputFile, report);
}
} // namespace Facades::Examples::PDF_XmpMetaData
```
