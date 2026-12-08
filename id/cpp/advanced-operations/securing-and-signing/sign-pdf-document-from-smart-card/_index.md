---
title: Menandatangani PDF dengan sertifikat lokal dan smart card di C++
linktitle: Sertifikat Lokal dan Smart Card
type: docs
weight: 50
url: /id/cpp/sign-pdf-document-from-smart-card/
description: Tinjau helper sertifikat lokal yang disediakan dan perilaku fallback tanpa tanda tangan dari contoh field tanda tangan dan smart card di Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Integrasikan Pemilihan Sertifikat ke dalam Contoh Penandatanganan PDF di C++
Abstract: Tinjau bagaimana contoh-contoh tersebut menggunakan sertifikat yang dipilih melalui ExternalSignature di Aspose.PDF for C++. Helper pemilihan sertifikat yang disediakan mengembalikan nullptr, sehingga contoh-contoh mengambil jalur fallback tanpa tanda tangan hingga pemilihan sertifikat diimplementasikan.
---

## Placeholder pemilihan sertifikat

Ini adalah placeholder, bukan implementasi yang membaca toko sertifikat atau berkomunikasi dengan kartu pintar.

1. Periksa GetLocalCertificate() di namespace SecuringAndSigning.
1. Perhatikan bahwa helper mengembalikan nullptr.
1. Sediakan implementasi seleksi sertifikat khusus aplikasi sebelum mengharapkan contoh-contoh yang bergantung untuk menandatangani PDF.

```cpp
namespace SecuringAndSigningExamples {

	// Placeholder retained from SecuringAndSigningExamples.getLocalCertificate.
	System::SharedPtr<System::Security::Cryptography::X509Certificates::X509Certificate2> GetLocalCertificate()
	{
		//// Sign with certificate selection in the windows certificate store
		//auto store = MakeObject<System::Security::Cryptography::X509Certificates::X509Store>(
		//	StoreLocation::CurrentUser);
		//store->Open(OpenFlags::ReadOnly);
		//auto sel = System::Security::Cryptography::X509Certificates::X509Certificate2UI::SelectFromCollection(store->get_Certificates(),
		//	nullptr, nullptr, X509SelectionFlag::SingleSelection);
		//return sel;
		throw System::NotImplementedException(u"GetLocalCertificate is not implemented. Please implement this function to retrieve a local certificate.");
	}

} // namespace SecuringAndSigningExamples
```

## Membuat field tanda tangan dengan fallback sertifikat

Meskipun namanya fungsi tersebut, contoh ini membuat field tanda tangan, bukan mengekstrak informasi tanda tangan yang sudah ada. Dengan helper yang diberikan, field yang tidak ditandatangani disimpan.

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat [SignatureField](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/) pada halaman 1 menggunakan Aspose::Pdf::Rectangle.
1. Panggil GetLocalCertificate().
1. Ketika tidak ada sertifikat yang dikembalikan, tambahkan field yang tidak ditandatangani, simpan PDF, lalu kembalikan.
1. Ketika sertifikat tersedia, buat [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/) dan atur propertinya.
1. Berikan nama dan tambahkan field tersebut, panggil metode [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/signaturefield/)-nya, dan simpan PDF.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Annotations/WidgetAnnotation.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Field.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Form.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/Signature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/SignatureField.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;

namespace SecuringAndSigningExamples {

	void GetSignatureInfoUsingSignatureField(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		auto signatureField = MakeObject<SignatureField>(
			document->get_Pages()->idx_get(1),
			MakeObject<Rectangle>(100, 400, 110, 410, true));
		auto selectedCertificate = GetLocalCertificate();
		if (selectedCertificate == nullptr) {
			std::cout << "Local certificate was not found." << std::endl;
			document->get_Form()->Add(signatureField, 1);
			document->Save(outputFile);
			return;
		}

		auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
		externalSignature->set_Authority(u"Me");
		externalSignature->set_Reason(u"Reason");
		externalSignature->set_ContactInfo(u"Contact");
		signatureField->set_PartialName(u"sig1");
		document->get_Form()->Add(signatureField, 1);
		signatureField->Sign(externalSignature);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## Contoh kartu pintar dengan fallback yang tidak ditandatangani

Kode yang diberikan tidak memilih atau mengakses kartu pintar. Implementasikan pemilihan sertifikat dan sediakan penyedia kunci privatnya sebelum mengharapkan output yang ditandatangani.

1. Buka PDF masukan sebagai sebuah [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat facade [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/) untuk dokumen.
1. Panggil GetLocalCertificate().
1. Ketika helper mengembalikan nullptr, cetak pesan, simpan PDF yang tidak ditandatangani, dan kembalikan.
1. Ketika sertifikat tersedia, buat sebuah [ExternalSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.forms/externalsignature/).
1. Atur penampilan tanda tangan PNG, panggil [Sign()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/sign/), dan simpan melalui [PdfFileSignature](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffilesignature/).

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <drawing/rectangle.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileSignature.h>
#include <Aspose.PDF.Cpp/InteractiveFeatures/Forms/ExternalSignature.h>
#include <Aspose.PDF.Cpp/Rectangle.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Forms;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SignWithSmartCard(System::String inputFile, System::String outputFile, System::String pngFile)
{
    {
        auto document = MakeObject<Document>(inputFile);
        auto pdfSignature = MakeObject<PdfFileSignature>(document);

        auto selectedCertificate = GetLocalCertificate();
        if (selectedCertificate == nullptr) {
            std::cout << "Local certificate was not found." << std::endl;
            document->Save(outputFile);
            return;
        }

        auto externalSignature = MakeObject<ExternalSignature>(selectedCertificate);
        pdfSignature->set_SignatureAppearance(pngFile);
        pdfSignature->Sign(1, u"Reason", u"Contact", u"Location", true,
        System::Drawing::Rectangle(100, 100, 200, 200), externalSignature);
        pdfSignature->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```
