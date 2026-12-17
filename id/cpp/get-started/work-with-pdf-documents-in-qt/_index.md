---
title: "Mengolah dokumen PDF di Qt"
linktitle: "Mengolah PDF di Qt"
type: docs
weight: 40
url: /id/cpp/work-with-pdf-documents-in-qt/
description: Gunakan Qt dan Aspose.PDF for C++ bersama-sama untuk mengonversi PDF dari antarmuka GUI Qt, memproses lanjutan PDF yang dihasilkan Qt, dan meninjau PDF yang dibuat oleh Aspose.PDF.
lastmod: "2026-12-17"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Mengonversi, memproses, dan melihat PDF di Qt dengan C++"
Abstract: "Pilih contoh Qt untuk mengubah PDF yang ada, memproses dokumen yang dibuat oleh QPdfWriter, atau menampilkan tabel PDF di QPdfView. Tinjau persyaratan build Linux yang dibagikan oleh ketiga proyek."
---

Qt dan Aspose.PDF for C++ dapat bekerja bersama dalam satu proyek dengan pertukaran data yang sederhana. Pada konverter, Qt menyediakan antarmuka grafis dan mengirimkan jalur file yang dipilih serta format output ke kode konversi, yang menggunakan Aspose.PDF. Dua contoh lainnya mengirimkan PDF yang disimpan dari satu pustaka ke yang lain.

## Memilih panduan

- [Mengonversi file PDF dalam aplikasi Qt Widgets](/pdf/id/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/). Pilih PDF sumber dan format output dalam dialog Qt, lalu gunakan Aspose.PDF untuk menyimpan hasil sebagai DOCX, XLSX, atau PDF/A-2b.
- [Memproses PDF yang dihasilkan Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/). Buat PDF dengan `QPdfWriter`, kemudian gunakan Aspose.PDF untuk menyimpan salinan arsip dan terenkripsi yang terpisah.
- [Menampilkan PDF di Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/). Buat tabel PDF dari data CSV dengan Aspose.PDF, kemudian buka file yang disimpan di penampil PDF Qt.

## Sebelum memulai {#before-you-begin}

- Gunakan Linux x86-64 dengan runtime glibc dan libstdc++ yang kompatibel, CMake 3.16 atau lebih baru, dan kompiler C++17. Proyek contoh CMake merujuk pada pustaka bersama Linux.
- Instal versi Qt dan modul pengembangan yang tercantum dalam panduan Anda. Perintah build dan run telah diverifikasi pada Ubuntu 24.04 x86-64 dengan Qt 6.9.3, GCC 13.3, dan CMake 3.28.
- Untuk instalasi Qt mandiri, setel `CMAKE_PREFIX_PATH` ke direktori kit Qt sebelum menjalankan CMake. Misalnya, gunakan `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` dan ganti dengan jalur instalasi Anda.
- Instal pustaka pengembangan OpenGL desktop (`libgl-dev` pada Ubuntu 24.04) untuk kit Qt yang diuji. Konverter dan penampil juga memerlukan sesi grafis serta dependensi untuk plugin platform Qt-nya. Untuk X11, dependensi tersebut meliputi `libxcb-cursor0` dan `libxcb-shape0` pada Ubuntu 24.04. [Persyaratan Qt untuk Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Mulailah dari direktori root proyek contoh yang dinamai. Pertahankan header Aspose.PDF dan header runtime CodePorting di bawah `include/` serta dua pustaka bersama SDK di bawah `lib/`. Target contoh mencakup kedua direktori header dan mengatur RPATH build sehingga executable dapat menemukan pustaka bersama.
