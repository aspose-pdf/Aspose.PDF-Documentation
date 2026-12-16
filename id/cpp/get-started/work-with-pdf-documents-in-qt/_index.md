---
title: "Mengolah dokumen PDF di Qt"
linktitle: "Mengolah PDF di Qt"
type: docs
weight: 40
url: /id/cpp/work-with-pdf-documents-in-qt/
description: "Bangun aplikasi Qt C++ yang mengubah PDF, memproses PDF yang dihasilkan Qt, dan menampilkan PDF dalam penampil Qt."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Mengonversi, memproses, dan melihat PDF di Qt dengan C++"
Abstract: "Pilih contoh Qt untuk mengubah PDF yang ada, memproses dokumen yang dibuat oleh QPdfWriter, atau menampilkan tabel PDF di QPdfView. Tinjau persyaratan build Linux yang dibagikan oleh ketiga proyek."
---

Gunakan Aspose.PDF for C++ untuk mengubah atau menghasilkan PDF dalam aplikasi Qt. Panduan ini menunjukkan cara mengubah PDF yang ada, memproses PDF yang dibuat oleh Qt, atau menampilkan dokumen Aspose.PDF dalam penampil Qt.

## Memilih panduan

- [Mengonversi file PDF dalam aplikasi Qt Widgets](/pdf/id/cpp/work-with-pdf-documents-in-qt/convert-pdf-in-qt/) untuk mengubah PDF yang ada menjadi DOCX, XLSX, atau PDF/A-2b dari dialog desktop.
- [Memproses PDF yang dihasilkan Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/process-qt-generated-pdf/) untuk membuat sebuah PDF dengan `QPdfWriter` dan kemudian menyimpan salinan arsip dan terenkripsi dengan Aspose.PDF.
- [Menampilkan PDF di Qt](/pdf/id/cpp/work-with-pdf-documents-in-qt/display-pdf-in-qt/) untuk menyimpan tabel CSV sebagai PDF dengan Aspose.PDF dan membukanya di `QPdfView`.

## Sebelum memulai {#before-you-begin}

- Gunakan Linux x86-64 dengan runtime glibc dan libstdc++ yang kompatibel, CMake 3.16 atau lebih baru, dan kompiler C++17. Proyek contoh CMake merujuk pada pustaka bersama Linux.
- Instal versi Qt dan modul pengembangan yang tercantum dalam panduan Anda. Perintah build dan run telah diverifikasi pada Ubuntu 24.04 x86-64 dengan Qt 6.9.3, GCC 13.3, dan CMake 3.28.
- Untuk instalasi Qt mandiri, setel `CMAKE_PREFIX_PATH` ke direktori kit Qt sebelum menjalankan CMake. Misalnya, gunakan `export CMAKE_PREFIX_PATH=/path/to/Qt/6.9.3/gcc_64` dan ganti dengan jalur instalasi Anda.
- Instal pustaka pengembangan OpenGL desktop (`libgl-dev` pada Ubuntu 24.04) untuk kit Qt yang diuji. Konverter dan penampil juga memerlukan sesi grafis serta dependensi untuk plugin platform Qt-nya. Untuk X11, dependensi tersebut meliputi `libxcb-cursor0` dan `libxcb-shape0` pada Ubuntu 24.04. [Persyaratan Qt untuk Linux](https://doc.qt.io/qt-6/linux-requirements.html)
- Mulailah dari direktori root proyek contoh yang dinamai. Pertahankan header Aspose.PDF dan header runtime CodePorting di bawah `include/` serta dua pustaka bersama SDK di bawah `lib/`. Target contoh mencakup kedua direktori header dan mengatur RPATH build sehingga executable dapat menemukan pustaka bersama.
