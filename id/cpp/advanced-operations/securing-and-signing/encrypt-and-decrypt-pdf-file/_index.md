---
title: Enkripsi dan dekripsi file PDF di C++
linktitle: Enkripsi dan Dekripsi PDF
type: docs
weight: 10
url: /id/cpp/set-privileges-encrypt-and-decrypt-pdf-file/
description: Atur izin PDF, enkripsi atau dekripsi dokumen, ubah kata sandi, dan uji kandidat kata sandi yang diberikan menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Kelola Kata Sandi, Enkripsi, dan Izin PDF di C++
Abstract: Pelajari cara menerapkan enkripsi kata sandi dan hak akses dokumen dengan Aspose.PDF for C++. Contoh-contoh tersebut juga menghapus enkripsi, mengubah kata sandi, dan menguji daftar kandidat kata sandi tetap.
---

## Mengenkripsi PDF dengan kata sandi

1. Buka file PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Pilih [Permissions](https://reference.aspose.com/pdf/cpp/aspose.pdf/permissions/)::ExtractContent dan [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/)::AESx128.
1. Panggil [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) dengan kata sandi pengguna dan pemilik contoh.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

	void EncryptPdfFile(System::String inputFile, System::String outputFile)
	{
		auto document = MakeObject<Document>(inputFile);

		document->Encrypt(u"user", u"owner", Permissions::ExtractContent, CryptoAlgorithm::AESx128);
		document->Save(outputFile);
	}

} // namespace SecuringAndSigning
```

## Tetapkan hak dokumen

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Mulai dengan [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/)::get_ForbidAll().
1. Aktifkan AllowScreenReaders.
1. Panggil [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) dengan kata sandi, hak akses, AESx128, dan false untuk encryptMetadata.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

void SetPrivilegesOnExistingPdfFile(System::String inputFile, System::String outputFile)
{
    {
        auto document = MakeObject<Document>(inputFile);

        auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
        documentPrivilege->set_AllowScreenReaders(true);
        document->Encrypt(u"user", u"owner", documentPrivilege, CryptoAlgorithm::AESx128, false);
        document->Save(outputFile);
    }
}

} // namespace SecuringAndSigning
```

## Dekripsi sebuah PDF

Kata sandi literal harus cocok dengan input PDF. System::String eksplisit memilih kelebihan beban konstruktor kata sandi.

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan kata sandi contoh yang dibungkus dalam System::String.
1. Panggil [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/).
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void DecryptPdfFile(System::String inputFile, System::String outputFile)
    {
        auto document = MakeObject<Document>(inputFile, String(u"password"));

        document->Decrypt();
        document->Save(outputFile);
    }

} //namespace SecuringAndSigning
```

## Mengubah kata sandi pengguna dan pemilik

1. Buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan kata sandi pemilik yang sudah ada.
1. Panggil [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/changepasswords/) dengan kata sandi pemilik lama dan kata sandi pengguna serta pemilik baru.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>

using namespace System;
using namespace Aspose::Pdf;

namespace SecuringAndSigningExamples {

    void ChangePassword(System::String inputFile, System::String outputFile)
    {

        auto document = MakeObject<Document>(inputFile, String(u"owner"));
        document->ChangePasswords(u"owner", u"newuser", u"newowner");
        document->Save(outputFile);
    }
} // namespace SecuringAndSigning
```

## Uji daftar kata sandi yang telah ditetapkan

Contoh ini mencatat sandi kandidat. Penangan pengecualian umumnya menandai setiap System::Exception yang terjaring sebagai sandi salah, bahkan ketika kesalahan lain menyebabkan kegagalan tersebut.

1. Buat [PdfFileInfo](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/), cetak IsEncrypted, dan tutup fasadanya.
1. Lakukan iterasi terhadap kandidat kata sandi yang diberikan.
1. Cobalah membuka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan setiap kandidat.
1. Cetak kata sandi yang berhasil dan jumlah halaman ketika setidaknya satu halaman tersedia.
1. Tangkap System::Exception dan lanjutkan ke kandidat berikutnya.

```cpp
#include <iostream>
#include <system/exceptions.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

namespace SecuringAndSigningExamples {

    void DetermineCorrectPasswordFromArray(System::String inputFile)
    {
        auto pdfFileInfo = MakeObject<PdfFileInfo>(inputFile);
        {
            std::cout << "File is password protected " << pdfFileInfo->get_IsEncrypted() << std::endl;

            pdfFileInfo->Close();
        }

        const String passwords[] = { u"test", u"test1", u"test2", u"test3", u"sample" };

        for (const auto& password : passwords) {
            try {
                auto document = MakeObject<Document>(inputFile, password);

                if (document->get_Pages()->get_Count() > 0) {
                    std::cout << "Password = " << password << " is correct" << std::endl;
                    std::cout << "Number of pages in document = " << document->get_Pages()->get_Count() << std::endl;
                    break;
                }
            }
            catch (const System::Exception&) {
                std::cout << "Password = " << password << " is not correct" << std::endl;
            }
        }
    }

} // namespace SecuringAndSigning
```

## Enkripsi kata sandi dalam contoh PubSecEncryption

Meskipun namanya demikian, fungsi ini tidak melakukan enkripsi kunci publik. Parameter sertifikat hanya dicetak; mereka tidak digunakan untuk mengenkripsi atau mendekripsi PDF.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan metadata dan halaman teks.
1. Panggil [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) dengan kata sandi pengguna dan pemilik, izin PrintDocument, dan algoritma yang diberikan.
1. Simpan PDF dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).
1. Buka kembali output dengan kata sandi pengguna dan cetak metadata serta teks yang diekstrak.
1. Panggil [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/decrypt/) dan simpan pubsec_decrypted_out.pdf.
1. Cetak nama file sertifikat dan kata sandi contoh.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/DocumentInfo.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Permissions.h>
#include <Aspose.PDF.Cpp/Security/CertificateEncryptionOptions.h>
#include <Aspose.PDF.Cpp/Text/TextAbsorber.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <iostream>
#include <system/collections/list.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>

using namespace System;
using namespace System::Collections::Generic;
using namespace System::Security::Cryptography::X509Certificates;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Security;
using namespace Aspose::Pdf::Text;

namespace SecuringAndSigningExamples {

void PubSecEncryption(CryptoAlgorithm cryptoAlgorithm, System::String publicCertificate, System::String inputPfx, System::String outputFile)
{
    const String pfxPassword = u"12345";
    auto publicCert = MakeObject<X509Certificate2>(System::IO::File::ReadAllBytes(publicCertificate));
    auto recipientCertificates = MakeObject<List<SharedPtr<X509Certificate2>>>();
    recipientCertificates->Add(publicCert);

    {
        auto document = MakeObject<Document>();

        document->get_Info()->set_Title(u"TestTitle");
        document->get_Info()->set_Author(u"TestAuthor");

        auto page = document->get_Pages()->Add();
        page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));

        document->Encrypt(Permissions::PrintDocument, cryptoAlgorithm, recipientCertificates);
        document->Save(outputFile);
    }

    {
        auto certOptions = MakeObject<CertificateEncryptionOptions>(publicCertificate, inputPfx, pfxPassword);
        auto document = MakeObject<Document>(outputFile, certOptions);

        std::cout << document->get_Info()->get_Title() << std::endl;
        std::cout << document->get_Info()->get_Author() << std::endl;

        auto textAbsorber = MakeObject<TextAbsorber>();
        document->get_Pages()->idx_get(1)->Accept(textAbsorber);
        std::cout << textAbsorber->get_Text() << std::endl;

        document->Save(System::IO::Path::Combine(System::IO::Path::GetDirectoryName(outputFile), u"pubsec_decrypted_out.pdf"));
    }

    std::cout << "Used certificate files: "
              << System::IO::Path::GetFileName(publicCertificate)
              << ", " << System::IO::Path::GetFileName(inputPfx)
              << " with password " << pfxPassword << std::endl;
}

} // namespace SecuringAndSigningExamples
```
