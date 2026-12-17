---
title: Memproses PDF buatan Qt dengan C++
linktitle: Memproses PDF buatan Qt
type: docs
weight: 20
url: /id/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/
description: Lakukan proses lanjutan pada PDF yang dibuat oleh QPdfWriter Qt dengan Aspose.PDF for C++ untuk menyimpan salinan terpisah PDF/A-3a dan salinan yang dienkripsi AES-256.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Contoh `pdf-cpp-qt-integration` menunjukkan cara menambahkan pascapemrosesan pada alur kerja pembuatan PDF yang sudah menggunakan Qt. Qt menggambar halaman dengan `QPainter` dan menulis PDF sementara dengan `QPdfWriter`. Setelah Qt selesai menulis, Aspose.PDF for C++ membuka PDF berdasarkan jalur file dan menyimpan dua salinan, satu dikonversi ke PDF/A-3a untuk pengarsipan dan satu lagi dienkripsi dengan AES-256.

## 1. Mengompilasi contoh integrasi

Gunakan Qt 6.9 atau lebih baru dengan Core, Gui, dan plugin platform offscreen, serta [prasyarat build bersama](/pdf/id/cpp/work-with-pdf-documents-in-qt/#before-you-begin). Sumber memanggil `QPdfWriter::setAuthor()`, yang Qt perkenalkan pada 6.9. [Referensi Qt QPdfWriter](https://doc.qt.io/qt-6/qpdfwriter.html)

### Mengonfigurasi target Qt

Di `CMakeLists.txt`, memerlukan CMake 3.16 dan C++17. Panggilan `find_package()` pertama mencari Qt 6 atau Qt 5 dan mengatur `QT_VERSION_MAJOR`. Yang kedua memuat Core dan Gui untuk versi tersebut. Pilih kit Qt 6.9 atau lebih baru untuk membangun contoh seperti yang ditulis. Core menyediakan kelas file sementara, jalur, dan pencatatan. Gui menyediakan `QGuiApplication`, `QPdfWriter`, dan `QPainter`.

~~~cmake
find_package(QT NAMES Qt6 Qt5 REQUIRED COMPONENTS Core Gui)
find_package(Qt${QT_VERSION_MAJOR} REQUIRED COMPONENTS Core Gui)
~~~

### Menambahkan SDK Aspose.PDF

Contoh menunjuk `AsposePdfSdkDir` ke root proyek dan mendefinisikan jalur ke dua pustaka bersama Linux x86-64 yang disertakan di bawah `lib/`. CMake berhenti pada waktu konfigurasi jika salah satu pustaka tidak ada. Target antarmuka `AsposePdfSdk` meneruskan direktori header SDK dan CodePorting serta pustaka-pustaka ke `SimplePdfIntegration` ketika eksekutabel menautkannya. Ini memungkinkan satu target membawa semua pengaturan SDK. [CMake interface libraries](https://cmake.org/cmake/help/latest/command/add_library.html#interface-libraries)

~~~cmake
add_library(AsposePdfSdk INTERFACE)
target_include_directories(AsposePdfSdk INTERFACE
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include>"
    "$<BUILD_INTERFACE:${AsposePdfSdkDir}/include/asposecpplib>"
)
target_link_libraries(AsposePdfSdk INTERFACE
    "${AsposePdfLibrary}"
    "${CodePortingLibrary}"
)

add_executable(SimplePdfIntegration
    main.cpp
)
target_link_libraries(SimplePdfIntegration PRIVATE
    Qt${QT_VERSION_MAJOR}::Core
    Qt${QT_VERSION_MAJOR}::Gui
    AsposePdfSdk
)
~~~

`BUILD_RPATH` eksekutabel menunjuk ke direktori `lib/` proyek. Jika Anda menginstal contoh, aturan instalasi menempatkan eksekutabel dan pustaka bersama di direktori biner dan pustaka standar platform. `INSTALL_RPATH` menemukan pustaka yang diinstal relatif terhadap eksekutabel.

Dari root proyek contoh, konfigurasikan dan bangun executable.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Menulis PDF sementara dengan Qt

Di `main.cpp`, atur `QT_QPA_PLATFORM` ke `offscreen` sebelum membuat `QGuiApplication`. Aplikasi konsol menginisialisasi kelas melukis Qt tanpa tampilan, menjalankan langkah-langkah pemrosesan dalam `main()`, dan keluar.

Buka sebuah `QTemporaryFile` di direktori sementara sistem. Qt menggantikan `XXXXXX` dalam templat dengan nilai unik. Jika pembukaan gagal, catat kesalahan dan keluar dengan status `1`. Simpan nama file yang dihasilkan dan tutup handle file sehingga `QPdfWriter` dapat membuka jalur yang sama. Objek `QTemporaryFile` tetap berada dalam lingkup untuk menghapus file saat `main()` mengembalikan. [Qt QTemporaryFile reference](https://doc.qt.io/qt-6/qtemporaryfile.html)

~~~cpp
qputenv("QT_QPA_PLATFORM", "offscreen");
QGuiApplication app(argc, argv);

QTemporaryFile temporaryPdf(QDir::temp().filePath("simple-pdf-integration-XXXXXX.pdf"));
temporaryPdf.setAutoRemove(true);
if (!temporaryPdf.open())
{
    qCritical() << "Failed to create temporary PDF file.";
    return 1;
}

const QString temporaryPdfPath = temporaryPdf.fileName();
temporaryPdf.close();
~~~

Berikan jalur sementara ke `QPdfWriter`. Atur ukuran halaman menjadi A4, resolusi menjadi 300 DPI, serta judul dan penulis dokumen. Periksa bahwa painter aktif sebelum menggambar teks contoh dengan Arial 16 poin. Panggil `painter.end()` untuk menyelesaikan penulisan sebelum Aspose.PDF membuka file.

~~~cpp
QPdfWriter writer(temporaryPdfPath);
writer.setPageSize(QPageSize(QPageSize::A4));
writer.setResolution(300);
writer.setAuthor("Aspose User");
writer.setTitle("Demo PDF");

QPainter painter(&writer);
if (!painter.isActive())
{
    qCritical() << "Failed to initialize PDF writer.";
    return 1;
}

painter.setFont(QFont("Arial", 16));
painter.drawText(200, 200, "Generated from a Qt 6 Console App!");
painter.end();
~~~

## 3. Mengonversi PDF buatan Qt ke PDF/A-3a

PDF sementara adalah input untuk kedua langkah pasca-pemrosesan. Bangun kedua jalur output dari direktori kerja saat ini. Gunakan `toSystemString()` untuk mengonversi jalur Qt ke tipe `System::String` milik SDK, kemudian panggil `convertToPdfA3a()` dengan jalur PDF sementara dan jalur untuk `converted_pdfa_3a.pdf`.

Helper membuka sumber sebagai Aspose.PDF `Document` dan melewatkan `PDF_A_3A` dalam `PdfFormatConversionOptions`. Jika `Convert()` melaporkan kegagalan, helper mencatat kesalahan dan mengembalikan `false`, dan `main()` keluar dengan status `1`. Setelah konversi berhasil, helper menyimpan salinan arsip dan mengembalikan `true`.

~~~cpp
bool convertToPdfA3a(const System::String &sourcePath,
                     const System::String &outputPath)
{
    auto pdfaDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto pdfaOptions = System::MakeObject<Aspose::Pdf::PdfFormatConversionOptions>(
        Aspose::Pdf::PdfFormat::PDF_A_3A);

    if (!pdfaDocument->Convert(pdfaOptions))
    {
        qCritical() << "PDF/A 3a conversion failed.";
        return false;
    }

    pdfaDocument->Save(outputPath);
    return true;
}
~~~

## 4. Menyimpan salinan terenkripsi secara terpisah

Setelah salinan arsip disimpan, `main()` memanggil `createEncryptedPdf()` dengan jalur PDF sementara asli dan jalur untuk `encrypted.pdf`. Penolong membuka sumber sebagai `Document` baru, menerapkan pengaturan enkripsi, dan menyimpan hasilnya. Ini menjaga salinan arsip tetap tersedia untuk validasi PDF/A.

~~~cpp
void createEncryptedPdf(const System::String &sourcePath,
                        const System::String &outputPath,
                        const System::String &ownerPassword)
{
    auto encryptedDocument = System::MakeObject<Aspose::Pdf::Document>(sourcePath);
    auto forbidAll = Aspose::Pdf::Facades::DocumentPrivilege::get_ForbidAll();
    encryptedDocument->Encrypt(
        System::String(""),
        ownerPassword,
        forbidAll,
        Aspose::Pdf::CryptoAlgorithm::AESx256,
        false);
    encryptedDocument->Save(outputPath);
}
~~~

Pemanggilan `Encrypt()` menggunakan `AESx256` dan preset izin `ForbidAll`. Kata sandi pengguna kosong memungkinkan file dibuka tanpa prompt, dan `Demo!123` adalah kata sandi pemilik contoh. `false` terakhir adalah nilai opsi `usePdf20`. `Save()` berikut menulis file terenkripsi.

Jika salah satu langkah pemrosesan melempar pengecualian standar C++ , `main()` mencatat pesan tersebut dan mengembalikan status `1`. Ketika kedua penyimpanan berhasil, aplikasi mencetak path mereka dan mengembalikan status `0`.

## 5. Menjalankan contoh dan memeriksa hasil

Dari akar proyek contoh, jalankan executable di direktori kerja yang dapat ditulisi.

~~~bash
cd build
./SimplePdfIntegration
~~~

1. Periksa konsol untuk pesan yang melaporkan kedua jalur output. Jika konversi PDF/A gagal, program keluar sebelum membuat salinan terenkripsi.
2. Buka `converted_pdfa_3a.pdf` dan pastikan bahwa itu berisi teks yang digambar oleh Qt. Untuk memeriksa kepatuhan PDF/A-3a dengan veraPDF, jalankan `verapdf --flavour 3a converted_pdfa_3a.pdf`.
3. Buka `encrypted.pdf` dan periksa properti keamanannya di pembaca PDF yang menampilkan enkripsi dan izin.

Di Linux, `pdfinfo encrypted.pdf` Poppler melaporkan `algorithm:AES-256` dan menunjukkan pencetakan, penyalinan, penyuntingan, serta anotasi sebagai tidak diizinkan. PDF sumber sementara dihapus ketika program berakhir.

[Kembali Bekerja dengan dokumen PDF di Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/)
