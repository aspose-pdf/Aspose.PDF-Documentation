---
title: Mengenkripsi dan mendekripsi file PDF di C++
linktitle: Mengenkripsi dan mendekripsi file PDF
type: docs
weight: 70
url: /id/cpp/protect-pdf-file/
description: Mengenkripsi dan mendekripsi PDF di C++, mengatur izin, mengubah kata sandi, serta memeriksa perlindungan kata sandi.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Mengelola Enkripsi, Izin, dan Kata Sandi PDF di C++
Abstract: Pelajari cara mengenkripsi dan mendekripsi file PDF menggunakan Aspose.PDF for C++ serta mengonfigurasi izin dokumen. Contoh-contoh tersebut juga mengubah kata sandi pengguna dan pemilik, memeriksa enkripsi, serta menguji kata sandi kandidat.
---

Mengelola enkripsi dan kata sandi PDF melalui API [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).

Kata sandi pengguna digunakan untuk membuka dokumen yang dilindungi. Kata sandi pemilik mengontrol akses ke operasi yang dibatasi. Konstanta kata sandi contoh di bawah ini menggambarkan penggunaan API; sediakan nilai kata sandi sendiri untuk dokumen Anda.

## Enkripsi PDF dengan izin yang dibatasi

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Larang semua operasi dengan [DocumentPrivilege::get_ForbidAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Aktifkan akses pembaca layar pada objek [DocumentPrivilege](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Panggil [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) dengan kata sandi pengguna dan pemilik, hak akses, serta [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) yang diatur ke AESx128.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPassword(System::String path_infile, System::String path_outfile)
{
    const auto document = MakeObject<Document>(path_infile);

    auto documentPrivilege = DocumentPrivilege::get_ForbidAll();
    documentPrivilege->set_AllowScreenReaders(true);

    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        documentPrivilege,
        CryptoAlgorithm::AESx128,
        false);
    document->Save(path_outfile);
}
```

## Enkripsi PDF dengan semua izin diizinkan

1. Buka PDF input sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Izinkan semua operasi dengan [DocumentPrivilege::get_AllowAll()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/documentprivilege/).
1. Panggil [Encrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/encrypt/) dengan password pengguna dan pemilik, hak istimewa, dan [CryptoAlgorithm](https://reference.aspose.com/pdf/cpp/aspose.pdf/cryptoalgorithm/) yang diatur ke RC4x128.
1. Simpan hasil dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void EncryptPdfFile(String path_infile, String path_outfile) {
	const String USER_PASSWORD(u"userpassword");
	const String OWNER_PASSWORD(u"ownerpassword");

    const auto document = MakeObject<Document>(path_infile);
    document->Encrypt(
        USER_PASSWORD,
        OWNER_PASSWORD,
        DocumentPrivilege::get_AllowAll(),
        CryptoAlgorithm::RC4x128,
        false);
    document->Save(path_outfile);
}
```

## Mendekripsi PDF

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan kata sandi penggunanya.
1. Hapus enkripsi dengan [Decrypt()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Simpan dokumen yang tidak terenkripsi dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DecryptPdfFile(String path_infile, String path_outfile) {
    const auto document = MakeObject<Document>(path_infile, String(OWNER_PASSWORD));
    document->Decrypt();
    document->Save(path_outfile);
}
```

## Mengubah kata sandi pengguna dan pemilik

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) menggunakan kata sandi pemilik saat ini.
1. Panggil [ChangePasswords()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) dengan kata sandi pemilik saat ini, kata sandi pengguna baru, dan kata sandi pemilik baru.
1. Simpan hasilnya dengan [Document::Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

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

## Memeriksa enkripsi dan uji kata sandi kandidat

1. Periksa apakah file dienkripsi dengan [PdfFileInfo::get_IsEncrypted()](https://reference.aspose.com/pdf/cpp/aspose.pdf.facades/pdffileinfo/get_isencrypted/).
1. Buat daftar kata sandi kandidat.
1. Untuk setiap kandidat, buka [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/) di dalam blok try.
1. Baca jumlah halaman dengan [PageCollection::get_Count()](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/get_count/).
1. Laporkan kandidat sebagai benar jika dokumen berisi setidaknya satu halaman.
1. Tangkap [InvalidPasswordException](https://reference.aspose.com/pdf/cpp/aspose.pdf/) dan laporkan kandidat yang salah.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Security/CryptoAlgorithm.h>
#include <Aspose.PDF.Cpp/Facades/DocumentPrivilege.h>
#include <Aspose.PDF.Cpp/Facades/PdfFileInfo.h>
#include <Aspose.PDF.Cpp/Exceptions/InvalidPasswordException.h>

constexpr auto USER_PASSWORD = u"userpassword";
constexpr auto OWNER_PASSWORD = u"ownerpassword";

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Facades;

void DetermineCorrectPasswordFromList(String path_infile) {
	const auto info = MakeObject<PdfFileInfo>(path_infile);

	std::cout << "File is password protected: " << info->get_IsEncrypted() << std::endl;

	auto passwords = MakeArray<String>({ u"test", u"test1", u"test2", USER_PASSWORD, OWNER_PASSWORD });
	for (auto& password : passwords) {
		try {
			const auto document = MakeObject<Document>(path_infile, password);

			int pageCount = document->get_Pages()->get_Count();
			if (pageCount > 0) {
				std::cout << "Password '" << password << "' is correct. Pages: " << pageCount << std::endl;
			}
		}
		catch (InvalidPasswordException ex) {
			std::cout << "Wrong password: " << password << std::endl;
		}
	}
}
```
