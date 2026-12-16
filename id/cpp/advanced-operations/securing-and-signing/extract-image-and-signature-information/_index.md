---
title: Ekstrak informasi tanda tangan PDF dalam C++
linktitle: Ekstrak Informasi Tanda Tangan
type: docs
weight: 40
url: /id/cpp/extract-image-and-signature-information/
description: Baca detail algoritma tanda tangan, ekstrak sertifikat atau gambar penampilan tanda tangan, dan periksa ekstraksi sertifikat menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Baca Detail Tanda Tangan PDF dan Ekspor Sumber Daya Tanda Tangan dalam C++
Abstract: Pelajari cara memeriksa informasi tanda tangan serta mengekstrak sumber daya dari bidang tanda tangan PDF dengan Aspose.PDF for C++. Contoh-contoh tersebut menyimpan sertifikat atau gambar penampilan pertama yang tersedia serta menunjukkan pemeriksaan keberhasilan ekstraksi sertifikat secara terpisah.
---

## Mencetak informasi algoritma tanda tangan

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat sebuah [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) facades untuk dokumen.
1. Panggil [GetSignaturesInfo()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).
1. Cetak ToString() untuk setiap objek informasi yang dikembalikan.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/Security/SignatureAlgorithmInfo.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void GetSignaturesInfo(System::String inputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto signature = MakeObject<PdfFileSignature>(document);

        for (const auto& signatureInfo : signature->GetSignaturesInfo()) {
            std::cout << signatureInfo->ToString() << std::endl;
        }
    }
}

} // namespace SecuringAndSigning
```

## Menyimpan sertifikat dari kolom tanda tangan

Fungsi ini dapat selesai tanpa membuat file jika tidak ada kolom yang menyediakan sertifikat. Fungsi ini hanya menyimpan hasil pertama yang tersedia.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan kata sandi pemilik contoh.
1. Iterasi melalui bidang formulir dan pilih objek [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Panggil [ExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) dan lewati aliran bernilai null.
1. Salin aliran sertifikat pertama yang tersedia ke outputFile, tutup output, lalu kembalikan.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractCertificate(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto certificateStream = signatureField->ExtractCertificate();

				if (certificateStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				certificateStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigningExamples
```

## Memeriksa ekstraksi sertifikat

Contoh ini menerima aliran sertifikat tetapi tidak menulisnya ke file.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan kata sandi pemilik contoh.
1. Buat [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) facade untuk dokumen tersebut.
1. E numerasi nama-nama tanda tangan.
1. Panggil [TryExtractCertificate()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) untuk setiap nama.
1. Tampilkan pesan saat ekstraksi berhasil.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

	void ExtractCertificateTryExtractCertificateMethod(System::String inputFile)
	{

		auto document = MakeObject<Document>(inputFile, String(u"owner"));
		auto signature = MakeObject<PdfFileSignature>(document);

		for (const auto& signatureName : signature->GetSignatureNames(true)) {
			SharedPtr<System::IO::Stream> certificate;
			if (signature->TryExtractCertificate(signatureName, certificate)) {
				std::cout << "The certificate extraction succeeded" << std::endl;
			}
		}

	}

} // namespace SecuringAndSigning
```

## Menyimpan gambar tampilan tanda tangan

Gambar tampilan adalah sumber daya tanda tangan visual, bukan bukti keabsahan kriptografis. Tidak ada file yang dibuat ketika tidak ditemukan aliran gambar yang cocok.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Lakukan iterasi pada bidang formulir dan pilih objek [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/).
1. Panggil [ExtractImage()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) dengan format JPEG dan lewati aliran bernilai null.
1. Salin aliran gambar pertama yang tersedia ke outputFile, tutup output, lalu kembalikan hasilnya.

```cpp
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/file_stream.h>
#include <system/io/stream.h>
#include <system/io/path.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Presentation/IndependentImpl/ImageFormat.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void ExtractImagesFromSignatureField(System::String inputFile, System::String outputFile)
	{

		auto document = MakeObject<Document>(inputFile);

		for (const auto& field : document->get_Form()) {
			if (!System::ExplicitCast<SignatureField>(field)) {
				continue;
			}

			auto signatureField = System::ExplicitCast<SignatureField>(field);
			{
				auto imageStream = signatureField->ExtractImage(System::Drawing::Imaging::ImageFormat::get_Jpeg());

				if (imageStream == nullptr) {
					continue;
				}
				auto output = System::IO::File::Create(outputFile);
				imageStream->CopyTo(output);
				output->Close();
				return;
			}
		}
	}

} // namespace SecuringAndSigning
```
