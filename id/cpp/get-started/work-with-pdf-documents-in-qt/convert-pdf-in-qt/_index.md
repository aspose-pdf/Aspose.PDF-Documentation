---
title: "Mengonversi file PDF dalam aplikasi Qt Widgets"
linktitle: "Mengonversi PDF di Qt"
type: docs
weight: 10
url: /id/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/
description: Gunakan Qt Widgets untuk antarmuka konverter dan Aspose.PDF for C++ untuk menyimpan PDF sebagai DOCX, XLSX, atau PDF/A-2b.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Membuat konverter Qt PDF untuk DOCX, XLSX, dan PDF/A-2b"
Abstract: "Buat dialog Qt Widgets yang memvalidasi path PDF dan menyimpan file yang dikonversi di samping yang asli. Periksa output dan tinjau log konversi jika konversi PDF/A-2b gagal."
---

Contoh `pdf-cpp-qt-converter` menunjukkan cara menggunakan Qt dan Aspose.PDF for C++ dalam satu aplikasi dengan keterikatan minimal. Qt Widgets menyediakan antarmuka desktop untuk memilih PDF, memilih format output, dan melaporkan hasilnya. Aspose.PDF membuka PDF yang dipilih, mengonversinya menjadi DOCX, XLSX, atau PDF/A-2b, dan menyimpan hasilnya di samping file sumber.

Penangan tombol menghubungkan dua bagian. Ia membaca jalur dan format yang dipilih dari kontrol Qt, lalu menggunakan API Aspose.PDF untuk memproses dokumen.

## 1. Membangun konverter

Gunakan Qt 5 atau Qt 6 dengan Widgets dan [prasyarat build umum](/pdf/id/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Mengonfigurasi target Qt

Dalam `CMakeLists.txt`, memerlukan CMake 3.16 dan C++17. Aktifkan `CMAKE_AUTOUIC` sehingga CMake menghasilkan `ui_dialog.h` dari `dialog.ui`, dan aktifkan `CMAKE_AUTOMOC` sehingga menghasilkan kode meta-objek untuk deklarasi `Q_OBJECT` di `dialog.h`. Contoh juga mengaktifkan `CMAKE_AUTORCC` untuk file sumber daya Qt. [Integrasi Qt dengan CMake](https://cmake.org/cmake/help/v3.28/manual/cmake-qt.7.html)

Pemanggilan `find_package()` pertama memilih Qt 6 atau Qt 5 dan menetapkan `QT_VERSION_MAJOR`. Yang kedua memuat Widgets untuk versi tersebut. Bangun `SimplePdfConverter` dari `main.cpp`, `dialog.cpp`, `dialog.h`, dan `dialog.ui`, kemudian tautkan ke `Qt${QT_VERSION_MAJOR}::Widgets`. Pada desktop Linux, contoh menggunakan `qt_add_executable()` untuk Qt 6 dan `add_executable()` untuk Qt 5. Untuk Qt 6, `MANUAL_FINALIZATION` menunda finalisasi hingga pemanggilan `qt_finalize_executable()` di akhir berkas. [Pembuatan dan finalisasi target Qt](https://doc.qt.io/qt-6/qt-add-executable.html)

### Menambahkan SDK Aspose.PDF

Setelah membuat target, atur jalur header dan pustaka relatif terhadap direktori proyek contoh. SDK Linux x86-64 yang dibundel memiliki dua pustaka bersama. Tautkan pustaka Aspose.PDF dan runtime CodePorting, serta tambahkan kedua direktori header sehingga include seperti `<Aspose.PDF.Cpp/Document.h>` dan `<system/exception.h>` dapat ditemukan.

```cmake
set(ASPOSE_PDF_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include")
set(ASPOSE_PDF_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so")
set(ASPOSE_PDF_TRANSLATOR_LIBRARY "${CMAKE_CURRENT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so")
```

Contoh memeriksa `Document.h` dan kedua pustaka pada waktu konfigurasi dan berhenti dengan kesalahan yang menyebutkan file atau direktori yang hilang. Kemudian menambahkan jalur include, menautkan pustaka, dan mengatur `BUILD_RPATH` ke direktori `lib/` contoh sehingga eksekutabel di pohon build dapat menemukan pustaka yang dibundel pada waktu run.

```cmake
target_include_directories(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_INCLUDE_DIR}"
    "${ASPOSE_PDF_INCLUDE_DIR}/asposecpplib"
)

target_link_libraries(SimplePdfConverter PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${ASPOSE_PDF_TRANSLATOR_LIBRARY}"
)

set_target_properties(SimplePdfConverter PROPERTIES
    BUILD_RPATH "${CMAKE_CURRENT_SOURCE_DIR}/lib"
)
```

Buka shell di root proyek contoh dan jalankan proses build.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

## 2. Menyiapkan dialog konverter

Di `main.cpp`, buat sebuah `QApplication`, tampilkan `Dialog`, dan mulai loop peristiwa. Di Qt Designer, buka `dialog.ui` untuk melihat jendela **Simple PDF Converter**. Sebuah bidang status hanya-baca berada di bagian atas, dengan bidang **Path** yang dapat diedit di bawahnya. **Browse** berada di bawah bidang path di sebelah kanan. Tiga pilihan format ditumpuk di sebelah kiri, dengan **Convert** di bawahnya.

| Kontrol | Nama objek Qt Designer | Tujuan |
| --- | --- | --- |
| Bidang status hanya-baca | `lineEdit_2` | Menampilkan apakah input siap, jalur yang disimpan, atau ada kesalahan. |
| kolom **Path** | `lineEdit` | Menerima jalur yang diketik atau jalur yang dipilih melalui **Browse**. |
| tombol **Browse** | `pushButton` | Membuka pemilih file PDF. |
| **to DOCX**, **to XLSX**, **to PDF/A** | `radioButton`, `radioButton_2`, `radioButton_3` | Memilih format keluaran. DOCX dipilih ketika jendela terbuka. |
| tombol **Convert** | `pushButton_2` | Memulai konversi. Tombol dinonaktifkan saat memulai. |

Konstruktor memanggil `ui->setupUi(this)` untuk membuat widget. Qt secara otomatis menghubungkan sinyal `clicked` setiap tombol ke slot privat yang bersesuaian di `dialog.h` menggunakan `on_<object_name>_<signal_name>()`. Jaga agar nama objek dan slot tetap sinkron jika Anda mengganti nama tombol di Qt Designer. [Koneksi slot otomatis Qt](https://doc.qt.io/qt-6/qmetaobject.html#connectSlotsByName)

### Menangani klik pada Browse

`on_pushButton_clicked()` membuka **Select a PDF file** di direktori rumah pengguna dengan filter `*.pdf`. Ketika pengguna memilih file, penangan menyalin path-nya ke `lineEdit`. Membatalkan mengembalikan path kosong, sehingga nilai bidang yang ada tetap dipertahankan.

```cpp
void Dialog::on_pushButton_clicked()
{
    QString filePath = QFileDialog::getOpenFileName(
        this,
        tr("Select a PDF file"),
        QDir::homePath(),
        tr("PDF files (*.pdf)")
        );
    if (!filePath.isEmpty()) {
        ui->lineEdit->setText(filePath);
    }
}
```

Apakah pengguna mengetikkan path atau memilih satu melalui **Browse**, mengubah bidang memicu `validateInputFile()` melalui sinyal `textChanged`nya. Validasi memangkas path, memeriksa bahwa itu mengidentifikasi file yang ada, dan membandingkan akhiran dengan `pdf` tanpa memperhatikan huruf besar/kecil. Dialog memperbarui status dan mengaktifkan **Convert** hanya setelah pemeriksaan ini lulus.

## 3. Mengonversi dan menyimpan PDF yang dipilih

### Memvalidasi input dan memilih jalur output

1. Di `Dialog::on_pushButton_2_clicked()`, baca dan pangkas jalur saat ini lagi. Periksa apakah jalur kosong, file hilang, atau akhiran selain `.pdf`. Ini menangkap perubahan seperti file yang dipindahkan setelah dialog mengaktifkan **Convert**. Jika gagal, tulis alasannya ke `lineEdit_2` dan kembali.
2. Baca tombol radio yang dicentang dan pilih ekstensi `docx`, `xlsx`, atau `pdf`. Jika tidak ada opsi yang dipilih, tampilkan kesalahan dan kembali.
3. Gunakan `QFileInfo::completeBaseName()` dan direktori sumber untuk membangun `<base>_convert.<extension>`. Misalnya, memilih **to PDF/A** untuk `report.v2.pdf` menghasilkan `report.v2_convert.pdf` di sebelah input.

```cpp
const QString outputPath = sourceInfo.dir().filePath(
    QStringLiteral("%1_convert.%2").arg(sourceInfo.completeBaseName(), outputExtension));
```

### Menjalankan konversi yang dipilih

Setelah penangan Qt memiliki jalur input, jalur output, dan format, muat sumber ke dalam Aspose.PDF `Document` di dalam blok `try`. Pembantu `toSystemString()` mengonversi jalur Qt menjadi string Aspose menggunakan UTF-8. Untuk DOCX atau XLSX, lewati opsi penyimpanan yang sesuai ke `Document::Save()`. Untuk PDF/A-2b, panggil `Document::Convert()` sebelum menyimpan.

```cpp
auto document = System::MakeObject<Aspose::Pdf::Document>(toSystemString(sourcePath));

if (ui->radioButton->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::DocSaveOptions>();
    options->set_Format(Aspose::Pdf::DocSaveOptions::DocFormat::DocX);
    document->Save(toSystemString(outputPath), options);
} else if (ui->radioButton_2->isChecked()) {
    auto options = System::MakeObject<Aspose::Pdf::ExcelSaveOptions>();
    options->set_Format(Aspose::Pdf::ExcelSaveOptions::ExcelFormat::XLSX);
    document->Save(toSystemString(outputPath), options);
} else {
    const QString logPath = outputPath + QStringLiteral(".log.xml");
    const bool converted = document->Convert(
        toSystemString(logPath),
        Aspose::Pdf::PdfFormat::PDF_A_2B,
        Aspose::Pdf::ConvertErrorAction::Delete);
    if (!converted) {
        ui->lineEdit_2->setText(tr("Error: PDF/A conversion failed. See %1").arg(logPath));
        return;
    }

    document->Save(toSystemString(outputPath));
}
```

Untuk PDF/A, `ConvertErrorAction::Delete` memungkinkan SDK menghapus konten yang tidak dapat dikonversi. Log konversi ditulis ke `<output>.log.xml`. Jika `Convert()` mengembalikan `false`, handler menampilkan jalur log dan kembali sebelum menyimpan PDF.

Jika pemuatan, konversi, atau penyimpanan menghasilkan Aspose.PDF atau pengecualian standar C++, handler menampilkan pesan pengecualian di bidang status dan kembali. Setelah penyimpanan berhasil, ia menampilkan `Success:` diikuti oleh jalur output.

## 4. Menjalankan dan memeriksa hasil

```bash
./build/SimplePdfConverter
```

1. Klik **Browse** dan pilih sebuah PDF di direktori yang dapat ditulis, seperti `report.pdf`.
2. Pilih **to DOCX**, lalu klik **Convert**. Periksa bidang status dan buka `report_convert.docx`.
3. Ulangi dengan **to XLSX** dan **to PDF/A**. Periksa `report_convert.xlsx`, `report_convert.pdf`, dan log konversi PDF/A `report_convert.pdf.log.xml`.

[Kembali ke panduan PDF di Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/)
