---
title: Mensertifikasi secara digital file PDF di C++
linktitle: Menandatangani secara Digital PDF
type: docs
weight: 20
url: /id/cpp/digitally-sign-pdf-file/
description: Menandatangani file PDF dengan PKCS#7 atau tanda tangan terpisah, serta mengonfigurasi server waktu terpercaya menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Menerapkan Tanda Tangan Digital dan Waktu Terpercaya PDF di C++
Abstract: Pelajari cara menandatangani halaman pertama PDF menggunakan kredensial PFX dan Aspose.PDF for C++. Contoh-contoh mencakup PKCS#7, tanda tangan terpisah SHA-256, contoh ECDSA, dan pengaturan waktu terpercaya.
---

## Menandatangani dengan PKCS#7

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) facade untuk dokumen tersebut.
1. Muat [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) dari file PFX dengan kata sandi contoh 12345.
1. Panggil [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) untuk halaman 1 dengan persegi panjang tanda tangan yang terlihat.
1. Simpan PDF yang ditandatangani dengan [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void SignDocument(System::String inputFile, System::String outputFile, System::String pfxFile)
	{
			auto document = MakeObject<Document>(inputFile);
			auto signature = MakeObject<PdfFileSignature>(document);

			auto pkcs = MakeObject<PKCS7>(pfxFile, u"12345");
			signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
			signature->Save(outputFile);
	}

} // namespace SecuringAndSigningExamples
```

## Tanda tangani dengan tanda tangan SHA-256 terpisah

1. Buka input PDF sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat fasad [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) untuk dokumen tersebut.
1. Buat [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) dari jalur PFX dan kata sandi dengan [DigestHashAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/digesthashalgorithm/)::Sha256.
1. Panggil [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) untuk halaman 1 dengan persegi panjang terlihat yang diberikan.
1. Simpan PDF yang ditandatangani dengan [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignDocumentPkcs7Detached(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## Contoh penandatanganan ECDSA

README yang diberikan melaporkan bahwa SDK 26.7.0 menolak algoritma 1.2.840.10045.2.1 saat menjalankan contoh ini. Pemanggilan sumber dipertahankan; konfirmasi dukungan di SDK Anda sebelum menggunakan alur kerja ini.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) fasad untuk dokumen tersebut.
1. Muat PFX ECDSA yang diberikan ke dalam [PKCS7Detached](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7detached/) dengan SHA-256.
1. Panggil [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) untuk halaman 1.
1. Simpan PDF yang ditandatangani dengan [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7Detached.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigning {

// Port of SecuringAndSigningExamples.signEcdsa.
void SignEcdsa(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7Detached>(pfxFile, password, DigestHashAlgorithm::Sha256);
        signature->Sign(1, true, System::Drawing::Rectangle(300, 100, 400, 200), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## Tandatangan menggunakan server timestamp

Menjalankan contoh ini menghubungi https://freetsa.org/tsr. Perlu akses jaringan dan layanan timestamp yang dapat dijangkau; pemeriksaan pembuatan dokumentasi tidak menghubungi layanan tersebut.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat fасаde [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) untuk dokumen.
1. Buat tanda tangan [PKCS7](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/pkcs7/) menggunakan path dan kata sandi PFX.
1. Tetapkan [TimestampSettings](https://reference.aspose.com/pdf/cpp/aspose.pdf/timestampsettings/) menggunakan URL server contoh dan SHA-256.
1. Panggil [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/) untuk halaman 1 dengan alasan, kontak, lokasi, dan persegi panjang yang telah disediakan.
1. Simpan PDF yang ditandatangani dengan [PdfFileSignature::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/save/).

```cpp
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/PKCS7.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/TimestampSettings.h>
#include <Aspose.PDF.Cpp/Rectangle.h>
#include <Aspose.PDF.Cpp/Security/DigestHashAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithTimeStampServer(System::String inputFile, System::String outputFile, System::String pfxFile, System::String password)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        auto pkcs = MakeObject<PKCS7>(pfxFile, password);
        pkcs->set_TimestampSettings(MakeObject<TimestampSettings>(u"https://freetsa.org/tsr", u"", DigestHashAlgorithm::Sha256));
        signature->Sign(1, u"Signature Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 100), pkcs);
        signature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
