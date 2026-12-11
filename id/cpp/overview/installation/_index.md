---
title: Memasang pustaka C++
linktitle: Instalasi
type: docs
weight: 40
url: /id/cpp/installation/
description: Instal atau perbarui paket Aspose.PDF.Cpp NuGet dan siapkan proyek C++ untuk pemrosesan PDF.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Instal dan Rujuk SDK PDF Native C++
Abstract: Tambahkan Aspose.PDF for C++ ke dalam proyek Visual Studio melalui NuGet atau gunakan distribusi SDK yang diunduh. Pulihkan paket, konfigurasikan proyek, dan verifikasi pengaturan dengan contoh PDF kecil.
---

# Menginstal Aspose.PDF for C++ di Windows

Gunakan paket [Aspose.PDF.Cpp asli](https://www.nuget.org/packages/Aspose.PDF.Cpp/) saat menambahkan Aspose.PDF ke proyek C++.

## Menginstal dengan NuGet

1. Buka proyek C++ Anda di Visual Studio.
1. Pilih Tools > NuGet Package Manager > Package Manager Console.
1. Jalankan perintah berikut:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Pulihkan paket dan bangun proyek.
1. Jalankan contoh pembuatan dokumen kecil untuk memverifikasi konfigurasi.

Untuk memilih rilis tertentu, tambahkan opsi -Version dengan versi paket yang tersedia.

## Memperbarui instalasi yang sudah ada

Jalankan perintah berikut di Konsol Manajer Paket:

```powershell
Update-Package Aspose.PDF.Cpp
```

Bangun ulang dan verifikasi alur kerja PDF aplikasi setelah pembaruan.

## Pasang dari distribusi

Unduh SDK yang sesuai dari [Rilis Aspose](https://releases.aspose.com/pdf/cpp/).. Konfigurasikan jalur include, jalur library, dan deployment runtime menggunakan petunjuk yang disertakan dalam distribusi tersebut.

Tinjau [Persyaratan Sistem](/pdf/id/cpp/system-requirements/) dan [Lisensi](/pdf/id/cpp/licensing/) sebelum proses deployment.

# Menginstal Aspose.PDF for C++ pada Linux

Instal SDK Aspose.PDF for C++ di samping proyek Anda, hubungkan pustaka bersamanya dengan CMake, dan hasilkan PDF untuk memverifikasi pengaturan. Contoh di bawah ini ditujukan untuk Linux x86-64.

## 1. Instal alat build dan sebuah font

Contoh ini menggunakan Clang dengan dukungan C++17 dan CMake versi 3.18 atau lebih baru. Di Ubuntu atau Debian, instal alat build dan font fallback contoh:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Untuk contoh x86-64 ini, `uname -m` harus melaporkan `x86_64`. Periksa persyaratan sistem dan catatan rilis untuk versi SDK yang akan Anda gunakan, terutama ketika membangun pada arsitektur lain. [Persyaratan sistem Aspose.PDF for C++](https://docs.aspose.com/pdf/id/cpp/system-requirements/)

Pasang paket font inti Microsoft pada mesin yang menjalankan contoh ini. Pada Ubuntu dan Debian, paket tersebut bernama `ttf-mscorefonts-installer`. Paket ini menyediakan Times New Roman, yang pertama kali dicoba oleh contoh ini, dan Arial, yang digunakan pada contoh rilis pabrikan.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Contoh ini beralih ke DejaVu Serif ketika Times New Roman tidak tersedia.

## 2. Tambahkan Linux SDK ke proyek Anda

Unduh arsip ZIP Aspose.PDF for C++ Linux sesuai dengan rilis yang Anda pilih. [Aspose.PDF untuk unduhan C++](https://releases.aspose.com/pdf/cpp/)

Buat direktori proyek dan ekstrak folder `include/` dan `lib/` dari arsip ZIP ke dalamnya. Pastikan struktur direktori di dalam kedua folder tetap utuh.

## 3. Buat proyek CMake dan contoh

Simpan file ini sebagai `CMakeLists.txt` di samping `include/` dan `lib/`. Jika rilis SDK Anda menggunakan nama file library bersama yang berbeda, perbarui dua path dalam `target_link_libraries` agar sesuai dengan file yang ada di `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)

project(aspose-pdf-example LANGUAGES CXX)

add_executable(aspose-pdf-example src/main.cpp)
set_target_properties(aspose-pdf-example PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${PROJECT_SOURCE_DIR}/lib/libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so"
    "${PROJECT_SOURCE_DIR}/lib/libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so"
)
```

Buat direktori `src/` dan simpan file ini sebagai `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"DejaVu Serif"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. Bangun dan verifikasi instalasi

Dari direktori proyek, jalankan:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake menempatkan executable Release di `dist/`. Program menulis `hello-world.pdf` ke direktori kerja saat ini, yang merupakan direktori proyek pada contoh ini. Buka PDF dan pastikan berisi satu halaman dengan teks “Hello, world!” berwarna kuning di atas latar belakang biru. Watermark evaluasi diharapkan muncul ketika aplikasi dijalankan tanpa lisensi. [Aspose.PDF untuk unduhan C++](https://releases.aspose.com/pdf/cpp/)

## Pemecahan masalah

- **File header atau pustaka tidak ditemukan saat build.** Periksa struktur direktori hasil ekstraksi, lalu bandingkan nama file dengan entri `target_include_directories` dan `target_link_libraries` pada file CMake proyek.
- **Pustaka bersama tidak ditemukan saat aplikasi dijalankan.** Jalankan `ldd ./dist/aspose-pdf-example` dan periksa entri yang tidak ditemukan. Untuk build lokal, simpan pustaka hasil ekstraksi di `lib/`. Jika file yang dapat dijalankan diterapkan ke lokasi lain, sertakan pustaka bersama yang diperlukan dan konfigurasikan pemuat agar dapat menemukannya di sistem target.
- **Contoh melaporkan bahwa font tidak ditemukan.** Jalankan `fc-list : family | sort -u` dan pastikan akun yang menjalankan contoh dapat menggunakan Times New Roman atau DejaVu Serif.

# Menginstal Aspose.PDF for C++ di macOS

Gunakan SDK macOS dengan Apple Clang dan CMake untuk membangun aplikasi baris perintah yang menghasilkan PDF satu halaman.

## 1. Menginstal alat build dan memeriksa arsitektur

Instal Xcode Command Line Tools dan CMake 3.18 atau yang lebih baru. [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [Unduhan CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Gunakan `arm64` untuk build native Apple Silicon atau `x86_64` untuk build Intel. Di Apple Silicon, jalankan perintah dalam sesi Terminal native untuk membangun aplikasi bagi `arm64`. Periksa persyaratan versi SDK. [Persyaratan sistem Aspose.PDF for C++](https://docs.aspose.com/pdf/id/cpp/system-requirements/) · [Dukungan Apple Silicon dari Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

Contoh menggunakan Times New Roman dan beralih ke Arial jika diperlukan. Gunakan Font Book agar akun yang menjalankan contoh dapat menggunakan setidaknya salah satu font tersebut.

## 2. Mengunduh dan mengekstrak SDK macOS

Unduh arsip ZIP berlabel **macOS** untuk versi yang dipilih. [Unduhan Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

Buat direktori proyek. Ekstrak arsip dan letakkan direktori `include/` serta `lib/` di direktori proyek dengan seluruh isinya. Dari direktori proyek, tampilkan daftar pustaka bersama dan arsitektur yang didukung:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifikasi pustaka bersama Aspose.PDF dan CodePorting untuk arsitektur target. Gunakan pustaka universal jika pustaka tersebut juga mendukung arsitektur target. Gunakan file header dan kedua pustaka dari versi SDK yang sama.

## 3. Buat proyek contoh

Simpan file ini sebagai `CMakeLists.txt` di samping `include/` dan `lib/`.

```cmake
cmake_minimum_required(VERSION 3.18)
project(aspose-pdf-example LANGUAGES CXX)

set(ASPOSE_PDF_LIBRARY "" CACHE FILEPATH "Aspose.PDF dylib")
set(CODEPORTING_LIBRARY "" CACHE FILEPATH "CodePorting dylib")

foreach(library IN ITEMS ASPOSE_PDF_LIBRARY CODEPORTING_LIBRARY)
    if(NOT EXISTS "${${library}}")
        message(FATAL_ERROR "Set ${library} to an existing dylib")
    endif()
endforeach()

get_filename_component(aspose_lib_dir "${ASPOSE_PDF_LIBRARY}" DIRECTORY)
get_filename_component(codeporting_lib_dir "${CODEPORTING_LIBRARY}" DIRECTORY)

add_executable(aspose-pdf-example src/main.cpp)
target_compile_features(aspose-pdf-example PRIVATE cxx_std_17)
target_include_directories(aspose-pdf-example SYSTEM PRIVATE
    "${PROJECT_SOURCE_DIR}/include"
    "${PROJECT_SOURCE_DIR}/include/asposecpplib"
)
target_link_libraries(aspose-pdf-example PRIVATE
    "${ASPOSE_PDF_LIBRARY}"
    "${CODEPORTING_LIBRARY}"
)
set_target_properties(aspose-pdf-example PROPERTIES
    BUILD_RPATH "${aspose_lib_dir};${codeporting_lib_dir}"
    RUNTIME_OUTPUT_DIRECTORY_RELEASE "${PROJECT_SOURCE_DIR}/dist"
)
```

Buat direktori `src/` dan simpan file ini sebagai `src/main.cpp`.

```cpp
#include <Aspose.PDF.Cpp/Document.h>
#include <Aspose.PDF.Cpp/Page.h>
#include <Aspose.PDF.Cpp/PageCollection.h>
#include <Aspose.PDF.Cpp/Color.h>
#include <Aspose.PDF.Cpp/Exceptions/FontNotFoundException.h>
#include <Aspose.PDF.Cpp/Text/Position.h>
#include <Aspose.PDF.Cpp/Text/FontRepository.h>
#include <Aspose.PDF.Cpp/Text/TextBuilder.h>
#include <Aspose.PDF.Cpp/Text/TextFragment.h>
#include <Aspose.PDF.Cpp/Text/TextFragmentState.h>

using namespace System;
using namespace Aspose::Pdf;
using namespace Aspose::Pdf::Text;

void SimpleExample(String outputFile)
{
    auto document = MakeObject<Document>();
    auto page = document->get_Pages()->Add();
    auto text = MakeObject<TextFragment>(u"Hello, world!");
    text->set_Position(MakeObject<Position>(100, 600));
    text->get_TextState()->set_FontSize(12);
    try
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Times New Roman"));
    }
    catch (const FontNotFoundException&)
    {
        text->get_TextState()->set_Font(FontRepository::FindFont(u"Arial"));
    }
    text->get_TextState()->set_BackgroundColor(Color::get_Blue());
    text->get_TextState()->set_ForegroundColor(Color::get_Yellow());
    MakeObject<TextBuilder>(page)->AppendText(text);
    document->Save(outputFile);
}

int main()
{
    SimpleExample(u"hello-world.pdf");
}
```

## 4. Membangun proyek dan memverifikasi instalasi

Dari direktori proyek, ganti kedua jalur placeholder dengan jalur file yang ditemukan di `lib/`. Atur `CMAKE_OSX_ARCHITECTURES` ke `x86_64` untuk build Intel.

```sh
cmake -S . -B build/release \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_COMPILER=clang++ \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DASPOSE_PDF_LIBRARY="$PWD/lib/<Aspose.PDF library filename>.dylib" \
  -DCODEPORTING_LIBRARY="$PWD/lib/<CodePorting library filename>.dylib"
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
open -a Preview hello-world.pdf
```

File yang dapat dijalankan ada di `dist/` dan menulis `hello-world.pdf` ke direktori kerja saat ini. Pastikan PDF memuat satu halaman dengan teks kuning “Hello, world!” di atas latar biru. SDK berjalan dalam mode evaluasi sampai lisensi diterapkan. [Unduhan Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

## Pemecahan masalah

- **Linker melaporkan arsitektur yang tidak kompatibel.** Jalankan `lipo -archs` pada setiap dylib dan pastikan keduanya memuat arsitektur yang diteruskan ke CMake. Gunakan direktori build baru saat beralih arsitektur.
- **macOS menampilkan “Library not loaded.”** Jalankan `otool -L ./dist/aspose-pdf-example` untuk memeriksa jalur dependensi yang tercatat. Simpan pustaka SDK di lokasi yang telah dikonfigurasi. Jika pustaka yang hilang merupakan dependensi tidak langsung, periksa jalur dependensinya dengan `otool -L`.
- **Contoh melaporkan bahwa font tidak ditemukan.** Buka Font Book dan pastikan Times New Roman atau Arial telah terinstal dan diaktifkan.
