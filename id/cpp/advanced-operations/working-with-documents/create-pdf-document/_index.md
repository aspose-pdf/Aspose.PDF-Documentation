---
title: Membuat dokumen PDF dalam C++
linktitle: Membuat dokumen PDF
type: docs
weight: 10
url: /id/cpp/create-pdf-document/
description: Membuat dokumen PDF dari teks dan membuat PDF hasil pemindaian dapatdicari dengan Tesseract OCR menggunakan Aspose.PDF for C++.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Membuat PDF Teks dan Dokumen Hasil Pindaian yang Dapat Dicari dalam C++
Abstract: Pelajari cara membuat halaman PDF yang berisi teks dengan Aspose.PDF for C++. Gunakan panggilan balik Tesseract hOCR eksternal untuk menambahkan teks yang dapat dicari ke PDF hasil pemindaian, atau merender halaman ke gambar dan menggabungkan output PDF Tesseract.
---

Membuat dokumen PDF dari teks dan membuat PDF hasil pemindaian dapatdicari dengan Tesseract OCR menggunakan Aspose.PDF for C++.

Contoh-contoh di bawah ini mencakup tiga alur kerja: membuat dokumen baru, menambahkan teks OCR melalui panggilan balik hOCR, dan membangun kembali dokumen dari halaman-halaman yang telah dirender. Setiap fungsi menerima jalur PDF keluaran melalui `outputFile`. Contoh-contoh OCR juga menerima PDF yang telah ada melalui `inputFile`.

## Membuat PDF dengan teks

Contoh berikut membuat sebuah PDF satu halaman yang berisi **Hello World!**. Parameter `outputFile` menentukan jalur PDF tujuan. Sebuah `Document` baru tidak memiliki halaman, sehingga tambahkan halaman sebelum menambahkan teks.

1. Buat [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Tambahkan halaman melalui [PageCollection](https://reference.aspose.com/pdf/cpp/aspose.pdf/pagecollection/).
1. Tambahkan [TextFragment](https://reference.aspose.com/pdf/cpp/aspose.pdf.text/textfragment/) berisi Hello World! ke paragraf-paragraf pada halaman tersebut.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <system/console.h>

#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Generator/Paragraphs.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void CreateNewDocument(String outputFile) {
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    page->get_Paragraphs()->Add(MakeObject<TextFragment>(u"Hello World!"));
    document->Save(outputFile);
}
```

## Membuat PDF yang dapat dicari dengan panggilan balik hOCR

Pasang Tesseract dan data bahasa yang diperlukan secara terpisah. Panggilan balik ini memanggil eksekusi OCR eksternal; Aspose.PDF mengonsumsi output hOCR-nya untuk menambahkan teks yang dapat dicari ke PDF yang dipindai. hOCR berisi teks yang diakui dan posisinya di dalam citra.

Atur `tesseractExecutable` ke eksekusi yang terpasang dan `language` ke kode bahasa yang terpasang, seperti `eng`. Atur `tessdata` ke direktori data bahasa Anda. Contoh ini melewati path ini ke Tesseract melalui `TESSDATA_PREFIX`.

Fungsi `CreateSearchablePdf` membuka PDF yang dipindai dan melewati panggilan balik `Document::CallBackGetHocr` ke `Convert(callback, true)`. Panggilan balik ini menulis setiap citra yang diberikan ke bitmap sementara dan menunggu hingga Tesseract selesai. Objek pembersihnya menghapus bitmap dan berkas hOCR saat panggilan balik kembali atau terjadi pengecualian.

1. Berikan path eksekusi Tesseract dan kode bahasa OCR yang terpasang.
1. Buat `Document::CallBackGetHocr` callback yang menyimpan setiap gambar sebagai bitmap sementara.
1. Jalankan Tesseract untuk menghasilkan hOCR dan periksa kode keluarannya.
1. Baca output hOCR dan bersihkan file-file sementara.
1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Panggil [Convert()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/convert/) dengan callback dan periksa hasil yang dikembalikan.
1. Simpan hasil dengan [Save()](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/save/).

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language ( u"eng");

    Document::CallBackGetHocr callback(
        std::function<String(const SharedPtr<System::Drawing::Image>&)>(
        [tesseractExecutable, language](const SharedPtr<System::Drawing::Image>& image) {
            const auto tempFile = System::IO::Path::GetTempFileNameSafe();
            struct TemporaryFiles {
                String path;
                ~TemporaryFiles() {
                    std::error_code error;
                    std::filesystem::remove(std::filesystem::path(path.ToWCS()), error);
                    std::filesystem::remove(std::filesystem::path((path + u".hocr").ToWCS()), error);
                }
            } cleanup{tempFile};
            auto bitmap = MakeObject<System::Drawing::Bitmap>(image);
            bitmap->Save(tempFile, System::Drawing::Imaging::ImageFormat::get_Bmp());
            const auto arguments = String::Format(u"\"{0}\" \"{0}\" -l \"{1}\" hocr", tempFile, language);
            auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
			const String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");
			info->get_EnvironmentVariables()->Add(u"TESSDATA_PREFIX", tessdata);
            info->set_UseShellExecute(false);
            info->set_CreateNoWindow(false);
            info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
            auto process = Diagnostics::Process::Start(info);
            if (process == nullptr) {
                throw InvalidOperationException(u"Could not start Tesseract.");
            }
            process->WaitForExit();
            if (process->get_ExitCode() != 0) {
                throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
            }
            return System::IO::File::ReadAllText(tempFile + u".hocr");
        }));
    auto document = MakeObject<Document>(inputFile);
    if (!document->Convert(callback, true)) {
        throw InvalidOperationException(u"Searchable PDF conversion failed.");
    }
    document->Save(outputFile);
}
```

## Membuat PDF yang dapat dicari dari halaman yang telah dirender

Contoh `CreateSearchablePdf2` menggunakan output PDF Tesseract, bukan panggilan balik hOCR. Contoh ini merender setiap halaman sumber sebagai gambar PNG dengan resolusi 600 DPI, menjalankan Tesseract untuk membuat PDF yang dapat dicari dari gambar tersebut, lalu menggabungkan PDF yang dihasilkan berdasarkan urutan halaman. Output dibangun kembali dari gambar yang dirender, sehingga elemen interaktif dan struktur dokumen yang sudah ada tidak dipertahankan oleh alur kerja ini.

Instal Tesseract dan data bahasa yang diperlukan sebelum menjalankan contoh ini. Perbarui `tesseractExecutable`, `language`, dan `tessdata` sesuai dengan instalasi Anda. Direktori output harus sudah ada dan dapat ditulis. Contoh ini memanfaatkan kembali `page.png` dan `page.pdf` di direktori tersebut; gunakan direktori khusus tanpa file dengan nama tersebut, dan hindari pelipatan proses bersamaan. File sementara akan dihapus setelah setiap penggabungan berhasil, tetapi mungkin tetap ada jika pemrosesan gagal.

1. Buka PDF masukan sebagai [Document](https://reference.aspose.com/pdf/cpp/aspose.pdf/document/).
1. Buat `PngDevice` dengan resolusi 600 DPI.
1. Atur jalur file sementara di direktori output.
1. Buat dokumen kosong untuk hasil gabungan.
1. Render setiap halaman ke file PNG sementara dan tutup aliran keluaran.
1. Jalankan Tesseract dengan opsi keluaran `pdf` dan periksa kode keluarnya.
1. Gabungkan PDF halaman yang dihasilkan ke dalam dokumen hasil.
1. Hapus gambar sementara dan PDF halaman.
1. Simpan PDF yang dapat dicari hasil gabungan ke `outputFile`.

```cpp
#include <filesystem>
#include <functional>
#include <system/diagnostics/process.h>
#include <system/diagnostics/process_start_info.h>
#include <system/diagnostics/process_window_style.h>
#include <system/console.h>
#include <system/exceptions.h>
#include <system/io/file.h>
#include <system/io/path.h>
#include <drawing/bitmap.h>
#include <drawing/imaging/image_format.h>
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Devices/PngDevice.h>
#include <Aspose.PDF.Cpp/Devices/Resolution.h>

using namespace System;
using namespace Aspose::Pdf;

void CreateSearchablePdf2(String inputFile, String outputFile)
{
	String tesseractExecutable ( u"C:\\Program Files\\Tesseract-OCR\\tesseract.exe");
	String language (u"eng");
	String tessdata(u"C:\\Program Files\\Tesseract-OCR\\tessdata");

	auto document = MakeObject<Document>(inputFile);
	auto pngDevice = MakeObject<Aspose::Pdf::Devices::PngDevice>(MakeObject<Aspose::Pdf::Devices::Resolution>(600));
	String outputDirectory = System::IO::Path::GetDirectoryName(outputFile);
    String tempImage = System::IO::Path::Combine(outputDirectory, u"page.png");
    String tempDoc = System::IO::Path::Combine(outputDirectory, u"page");
    String tempPdf = System::IO::Path::Combine(outputDirectory, u"page.pdf");
    String tempLog = System::IO::Path::Combine(outputDirectory, u"page.log");

	auto resultDocument = MakeObject<Document>();
	const auto arguments = String::Format(u"\"{0}\" \"{1}\" -l {2} --tessdata-dir \"{3}\" pdf", tempImage, tempDoc, language, tessdata);
	System::Console::WriteLine(u"Running Tesseract with arguments: " + arguments);
	for (const auto& page : document->get_Pages())
	{
		auto stream = System::IO::File::OpenWrite(tempImage);
		pngDevice->Process(page, stream);
		stream->Close();

		auto info = MakeObject<Diagnostics::ProcessStartInfo>(tesseractExecutable, arguments);
		info->set_UseShellExecute(false);
		info->set_CreateNoWindow(true);
		info->set_WindowStyle(Diagnostics::ProcessWindowStyle::Normal);
		auto process = Diagnostics::Process::Start(info);
		if (process == nullptr) {
		    throw InvalidOperationException(u"Could not start Tesseract.");
		}
		process->WaitForExit();
		if (process->get_ExitCode() != 0) {
		    throw InvalidOperationException(u"Tesseract failed to generate hOCR.");
		}

		resultDocument->Merge(MakeArray<String>({ tempPdf }));

		System::IO::File::Delete(tempImage);
		System::IO::File::Delete(tempPdf);
	}

	resultDocument->Save(outputFile);
}
```
