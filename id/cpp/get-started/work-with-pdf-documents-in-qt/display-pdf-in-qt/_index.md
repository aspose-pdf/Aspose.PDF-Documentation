---
title: Menampilkan PDF yang dihasilkan di aplikasi Qt Widgets
linktitle: Menampilkan PDF di Qt
type: docs
weight: 30
url: /id/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/
description: Buat tabel PDF dari data CSV dengan Aspose.PDF for C++, lalu muat dan tampilkan PDF yang disimpan dengan Qt.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
---

Contoh `pdf-cpp-qt-viewer` mengirimkan PDF dari Aspose.PDF for C++ ke Qt. Aspose.PDF membuat tabel dari data CSV dan menyimpannya sebagai PDF. Qt memuat file yang disimpan dengan `QPdfDocument` dan menampilkannya dengan `QPdfView` di jendela yang sama tempat pengguna memilih CSV.

## 1. Mengompilasi penampil

Gunakan Qt 6 dengan Widgets, Pdf, dan PdfWidgets serta [prasyarat build bersama](/pdf/id/cpp/work-with-pdf-documents-in-qt/#before-you-begin).

### Mengonfigurasi target Qt

Di `CMakeLists.txt`, diperlukan CMake 3.16 dan C++17. Temukan modul Qt 6 yang digunakan oleh penampil. Widgets menyediakan jendela utama, tombol, dan pemilih file. Pdf menyediakan `QPdfDocument`, yang memuat PDF yang disimpan. PdfWidgets menyediakan `QPdfView`, yang menampilkannya.

Panggil `qt_standard_project_setup()` sebelum membuat executable. Ini mengaktifkan `AUTOMOC` untuk kode meta‑objek Qt dan `AUTOUIC` untuk menghasilkan `ui_mainwindow.h` dari form Designer. Sertakan titik masuk aplikasi, implementasi jendela, header, dan form dalam target. [referensi pengaturan proyek Qt](https://doc.qt.io/qt-6/qt-standard-project-setup.html)

~~~cmake
find_package(Qt6 REQUIRED COMPONENTS Widgets Pdf PdfWidgets)

qt_standard_project_setup()

qt_add_executable(SimplePdfViewer
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)
~~~

### Menambahkan SDK Aspose.PDF

Tambahkan `include/` untuk header Aspose.PDF dan `include/asposecpplib/` untuk header runtime CodePorting. Hubungkan executable ke tiga modul Qt dan kedua pustaka bersama Linux x86-64 yang disertakan. Di blok properti target, `BUILD_RPATH` mengarah ke `${CMAKE_SOURCE_DIR}/lib` sehingga executable dapat menemukan pustaka tersebut saat Anda menjalankannya dari pohon pembangunan.

~~~cmake
target_include_directories(SimplePdfViewer PRIVATE
    ${CMAKE_SOURCE_DIR}/include
    ${CMAKE_SOURCE_DIR}/include/asposecpplib
)

target_link_libraries(SimplePdfViewer PRIVATE
    Qt${QT_VERSION_MAJOR}::Widgets
    Qt${QT_VERSION_MAJOR}::Pdf
    Qt${QT_VERSION_MAJOR}::PdfWidgets
    ${CMAKE_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
    ${CMAKE_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
)
~~~

Dari root proyek contoh, konfigurasikan dan bangun eksekutabel.

~~~bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
~~~

## 2. Menyiapkan jendela penampil

Buka `mainwindow.ui` di Qt Designer untuk melihat jendela **Simple PDF Viewer**. Widget pusat menumpuk tombol **Create PDF from CSV...** (`createPdfFromCsvButton`) di atas area pratinjau (`pdfViewerContainer`). Pratinjau dimulai kosong. Bilah status di bagian bawah melaporkan jalur file yang disimpan atau kesalahan.

Di `mainwindow.cpp`, konstruktor membuat sebuah `QPdfDocument` dan sebuah `QPdfView`, kemudian memanggil `ui->setupUi(this)` untuk membuat widget dari formulir. Ia menempatkan tampilan di dalam kontainer pratinjau tanpa margin tambahan, melampirkan dokumen, mengaktifkan pengguliran melintasi halaman, dan menyesuaikan setiap halaman ke tampilan. Panggilan `connect()` terakhir menghubungkan sinyal `clicked` tombol ke `onCreatePdfFromCsvClicked()`. [Qt QPdfView reference](https://doc.qt.io/qt-6/qpdfview.html)

~~~cpp
auto *viewerLayout = new QVBoxLayout(ui->pdfViewerContainer);
viewerLayout->setContentsMargins(0, 0, 0, 0);
viewerLayout->addWidget(m_pdfView);

m_pdfView->setDocument(m_pdfDocument);
m_pdfView->setPageMode(QPdfView::PageMode::MultiPage);
m_pdfView->setZoomMode(QPdfView::ZoomMode::FitInView);

connect(ui->createPdfFromCsvButton, &QPushButton::clicked,
        this, &MainWindow::onCreatePdfFromCsvClicked);
~~~

## 3. Memuat baris CSV dan membuat tabel PDF

Ketika pengguna mengklik **Create PDF from CSV...**, `onCreatePdfFromCsvClicked()` membuka pemilih **Select CSV file** dengan filter **CSV files** dan **All files**. Jika pengguna membatalkan, penangan kembali sebelum membaca atau menulis file.

1. Panggil `LoadCsvRows()` dengan jalur yang dipilih. Ia membaca satu baris dalam satu waktu, melacak baris terpanjang, dan menambahkan sel kosong pada baris yang lebih pendek. Gunakan CSV UTF-8 dengan satu catatan per baris. Parser menangani koma yang dikutip dan kutipan ganda dalam sebuah bidang.
2. Jika CSV tidak dapat dibuka atau kosong, tampilkan **CSV error** dan kembali. Helper `showError()` pada contoh menampilkan detail di bilah status dan kotak pesan.
3. Gunakan `QFileInfo` untuk membangun jalur PDF di direktori CSV. `completeBaseName()` mempertahankan titik dalam nama, sehingga `schedule.v2.csv` menjadi `schedule.v2.pdf`.
4. Berikan baris yang diurai, jumlah kolom, dan jalur output ke `CreatePdfWithTable()`. Jika pembuatan atau penyimpanan gagal, tampilkan **PDF creation error** dan kembali sebelum mencoba memuat file.

~~~cpp
const QFileInfo csvFileInfo(csvPath);
const QString pdfPath =
    csvFileInfo.absolutePath() + QLatin1Char('/') + csvFileInfo.completeBaseName() + QStringLiteral(".pdf");

if (!CreatePdfWithTable(rows, columnCount, pdfPath, &errorMessage)) {
    showError(tr("PDF creation error"), errorMessage);
    return;
}
~~~

Dalam `CreatePdfWithTable()`, buat dokumen, tambahkan halaman, dan isi tabel dari baris yang diurai. Contoh ini menerapkan batas dan padding sel, kemudian memberi warna pada baris pertama dan mengulangnya pada halaman berikutnya. Ini menambahkan tabel ke paragraf halaman dan menyimpan dokumen melalui Aspose.PDF.

~~~cpp
auto document = System::MakeObject<Aspose::Pdf::Document>();
auto page = document->get_Pages()->Add();
auto table = System::MakeObject<Aspose::Pdf::Table>();

table->set_ColumnAdjustment(Aspose::Pdf::ColumnAdjustment::AutoFitToWindow);
table->set_Border(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_Gray()));
table->set_DefaultCellBorder(System::MakeObject<Aspose::Pdf::BorderInfo>(
    Aspose::Pdf::BorderSide::All, 0.5f, Aspose::Pdf::Color::get_LightGray()));
table->set_DefaultCellPadding(System::MakeObject<Aspose::Pdf::MarginInfo>(4.0, 4.0, 4.0, 4.0));
table->set_RepeatingRowsCount(1);

for (std::size_t rowIndex = 0; rowIndex < rows.size(); ++rowIndex) {
    const QStringList &rowValues = rows[rowIndex];
    auto row = table->get_Rows()->Add();

    if (rowIndex == 0) {
        row->set_BackgroundColor(Aspose::Pdf::Color::get_LightGray());
    }

    for (int columnIndex = 0; columnIndex < columnCount; ++columnIndex) {
        row->get_Cells()->Add(ToSystemString(rowValues.at(columnIndex)));
    }
}

page->get_Paragraphs()->Add(table);
document->Save(ToSystemString(pdfPath));
~~~

## 4. Memuat PDF yang disimpan

Setelah `CreatePdfWithTable()` berhasil, penangan klik mengirimkan jalur yang disimpan ke `QPdfDocument::load()`. Tampilan yang terlampir menampilkan dokumen setelah dimuat, dan bilah status menunjukkan jalur output selama sepuluh detik. Jika pemuatan gagal, penangan menunjukkan **PDF viewer error** dan melaporkan jalur PDF yang sudah disimpan. [Qt QPdfDocument reference](https://doc.qt.io/qt-6/qpdfdocument.html)

~~~cpp
const QPdfDocument::Error loadError = m_pdfDocument->load(pdfPath);
if (loadError != QPdfDocument::Error::None) {
    showError(tr("PDF viewer error"), tr("The PDF was created, but the viewer could not open it."));
    statusBar()->showMessage(tr("Created PDF at %1").arg(pdfPath), 10000);
    return;
}

statusBar()->showMessage(tr("Created and loaded PDF: %1").arg(pdfPath), 10000);
~~~

## 5. Menjalankan contoh dan memeriksa hasil

~~~bash
./build/SimplePdfViewer
~~~

1. Klik **Create PDF from CSV...** dan pilih `sample_data/schedule.csv`. Gunakan salinan yang dapat ditulis jika folder contoh bersifat baca-saja.
2. Periksa bahwa `schedule.pdf` muncul di sebelah CSV dan tabel terlihat di jendela.
3. Coba CSV yang cukup panjang untuk memuat beberapa halaman. Gulir ke bawah dan konfirmasi bahwa baris pertama diulang sebagai header tabel.

[Kembali Bekerja dengan dokumen PDF di Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/)
