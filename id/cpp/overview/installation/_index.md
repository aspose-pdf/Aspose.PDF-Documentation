---
title: Memasang pustaka C++
linktitle: Instalasi
type: docs
weight: 40
url: /id/cpp/installation/
description: Instal atau perbarui paket Aspose.PDF.Cpp NuGet dan siapkan proyek C++ untuk memproses PDF.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Instal dan Rujuk SDK PDF Native C++
Abstract: Tambahkan Aspose.PDF for C++ ke proyek Visual Studio melalui NuGet atau gunakan distribusi SDK yang diunduh. Pulihkan paket, konfigurasikan proyek, dan verifikasi pengaturan dengan contoh PDF kecil.
---

## Menginstal Aspose.PDF for C++ di Windows

Gunakan paket [Aspose.PDF.Cpp asli](https://www.nuget.org/packages/Aspose.PDF.Cpp/) saat menambahkan Aspose.PDF ke proyek C++.

### Menginstal dengan NuGet

1. Buka proyek C++ Anda di Visual Studio.
1. Pilih **Tools > NuGet Package Manager > Package Manager Console**.
1. Jalankan perintah berikut:

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. Pulihkan paket dan bangun proyek.
1. Jalankan contoh pembuatan dokumen sederhana untuk memverifikasi konfigurasi.

Untuk memilih rilis tertentu, tambahkan opsi `-Version` dengan versi paket yang tersedia.

### Memperbarui instalasi yang sudah ada

Jalankan perintah berikut di Konsol Manajer Paket:

```powershell
Update-Package Aspose.PDF.Cpp
```

Bangun ulang dan verifikasi alur kerja aplikasi PDF setelah pembaruan.

### Menginstal dari paket distribusi

Unduh SDK yang sesuai dari [Rilis Aspose](https://releases.aspose.com/pdf/cpp/). Konfigurasikan jalur include, jalur library, dan deployment runtime menggunakan petunjuk yang disertakan dalam distribusi tersebut.

Tinjau [Persyaratan Sistem](/pdf/id/cpp/system-requirements/) dan [Lisensi](/pdf/id/cpp/licensing/) sebelum proses deployment.

## Menginstal Aspose.PDF for C++ pada Linux

Arsip ZIP SDK Linux mencakup header, pustaka bersama, proyek contoh, dan dokumen lisensi. Misalnya, `Aspose.PDF.Cpp.26.11.Linux.zip` memiliki susunan berikut (file header dan file build yang dihasilkan disingkat):

```text
Aspose.PDF.Cpp.26.11.Linux.zip
├── ReadMe.txt
├── include/
│   ├── Aspose.PDF.Cpp/
│   │   └── ...
│   └── asposecpplib/
│       └── ...
├── lib/
│   ├── libAspose.PDF.Cpp_x86_64_libstdcpp_libc2.27.so
│   └── libcodeporting.translator.cs2cpp.framework_x86_64_libstdcpp_libc2.23.so
├── example/
│   ├── CMakeLists.txt
│   ├── build_clang.sh
│   ├── source/
│   │   └── main.cpp
│   └── build/
│       ├── Aspose.Pdf.Cpp.Example
│       ├── helloworld.pdf
│       ├── helloworld.docx
│       ├── CMakeCache.txt
│       ├── CMakeFiles/
│       │   └── ...
│       ├── cmake_install.cmake
│       └── Makefile
└── license/
    ├── 3rdParty.pdf
    └── eula.txt
```

- **`ReadMe.txt`** menjelaskan dukungan Clang pada rilis, minimum CMake 3.18, dan pengaturan font untuk contoh yang disertakan.
- **`include/Aspose.PDF.Cpp/`** berisi header API PDF. **`include/asposecpplib/`** berisi header kerangka kerja C++ yang mendukung. Tambahkan kedua `include/` dan `include/asposecpplib/` ke jalur include proyek Anda, sebagaimana ditunjukkan dalam contoh CMake di bawah.
- **`lib/`** berisi pustaka bersama Aspose.PDF dan CodePorting untuk Linux x86-64. Tautkan kedua pustaka tersebut dan buat mereka tersedia bagi pemuat runtime. Simpan header dan pustaka dari rilis yang sama bersama-sama.
- **`example/`** berisi proyek CMake dan kode sumber yang membuat `helloworld.pdf` dan `helloworld.docx`. Arsip juga menyertakan file eksekusi, dokumen yang dihasilkan, dan artefak build CMake di `example/build/`. Bangun kembali contoh untuk lingkungan Anda alih‑alih menggunakan konfigurasi CMake yang di‑cache. Skrip `build_clang.sh` yang disertakan menghapus dan membuat kembali `build/` relatif terhadap direktori saat ini, jadi jalankan dari `example/` hanya setelah menyimpan file apa pun yang Anda butuhkan di sana.
- **`license/`** berisi perjanjian lisensi pengguna akhir dan pemberitahuan pihak ketiga. Dokumen ini tidak mengaktifkan lisensi yang dibeli; lihat [Lisensi](/pdf/id/cpp/licensing/) untuk instruksi aktivasi.

Instruksi di bawah ini ditujukan untuk Linux x86-64 dan menggunakan contoh terpisah yang membuat `hello-world.pdf`. Ekstrak direktori `include/` dan `lib/` dari archive's, letakkan berdampingan dengan proyek Anda, pertahankan struktur internalnya, kemudian ikuti penyiapan Ubuntu dan langkah‑langkah CMake bersama di bawah ini.

### Menginstal di Ubuntu 18.04

Pada Ubuntu 18.04 (Bionic Beaver), siapkan lingkungan x86-64 sebelum melanjutkan dengan contoh Linux. Pilih rilis SDK yang persyaratannya mendukung distribusi ini; perintah ini tidak menjamin kompatibilitas dengan setiap rilis SDK.

Instal Clang 6 dan font cadangan contoh:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 menyediakan [Clang 6 secara default](https://ubuntu.com/developers/docs/reference/availability/llvm/). Jika rilis SDK Anda membutuhkan kompiler yang lebih baru, instal kompiler yang didukung tersebut dan gunakan nama eksekutabelnya di bawah ini.

Paket CMake 3.10 pada distribusi ini lebih lama daripada minimum 3.18 yang digunakan dalam panduan ini. Instal CMake 3.18 atau yang lebih baru dari [unduhan resmi CMake](https://cmake.org/download/), dengan memilih versi dan metode instalasi yang kompatibel dengan Ubuntu 18.04. Pastikan bahwa instalasi berada di `PATH` Anda, lalu periksa versinya:

```sh
cmake --version
```

Lanjutkan dengan langkah 2 dan 3 di bawah ini untuk mengekstrak SDK Linux dan membuat `CMakeLists.txt` serta `src/main.cpp`. DejaVu Serif sudah cukup untuk font cadangan contoh; menginstal font inti Microsoft bersifat opsional.

Untuk langkah 4, gunakan direktori build terpisah dan pilih kompiler yang diinstal secara eksplisit:

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Periksa bahwa `ldd` tidak melaporkan pustaka sebagai `not found`, kemudian buka `hello-world.pdf` dan verifikasi output yang dijelaskan pada langkah 4. Jika sebuah pustaka memerlukan versi GLIBC atau GLIBCXX yang lebih baru, gunakan SDK yang kompatibel dengan Ubuntu 18.04 atau pindah ke sistem operasi yang didukung oleh SDK tersebut.

### Menginstal di Ubuntu 26.04

Pada Ubuntu 26.04 LTS, instal alat build dan font fallback sampel:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Untuk contoh ini, `uname -m` harus melaporkan `x86_64`. Proyek membutuhkan dukungan C++17 dan CMake 3.18 atau yang lebih baru. Ubuntu 26.04 menyediakan [Clang 21 secara default](https://ubuntu.com/developers/docs/reference/availability/llvm/). Periksa [persyaratan dan catatan rilis untuk versi SDK Anda](https://releases.aspose.com/pdf/cpp/) sebelum memilih kompilator; ketersediaan alat-alat ini tidak serta merta mengonfirmasi dukungan SDK untuk Ubuntu 26.04.

Sampel mencoba Times New Roman dan beralih ke DejaVu Serif, yang sudah diinstal di atas. Secara opsional, instal font inti Microsoft:

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Selesaikan langkah 2 dan 3 dalam pengaturan bersama di bawah ini, kemudian bangun dan jalankan sampel dengan direktori build terpisah:

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Periksa bahwa `ldd` melaporkan tidak ada pustaka sebagai `not found`. Buka `hello-world.pdf` dan verifikasi output yang dijelaskan pada langkah 4 di bawah ini.

### Menyiapkan proyek Linux untuk kedua versi Ubuntu

Setelah menginstal alat untuk versi Ubuntu Anda (langkah 1), gunakan tata letak SDK dan contoh berikut untuk salah satu distribusi. Simpan header dan pustaka bersama dari rilis SDK yang sama.

#### 2. Menambahkan SDK Linux ke proyek

Pada [halaman rilis Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), pilih rilis Anda dan unduh arsip ZIP Linux-nya.

Buat direktori proyek, lalu ekstrak folder `include/` dan `lib/` dari arsip ZIP ke dalamnya. Pastikan struktur direktori di dalam kedua folder tetap utuh.

#### 3. Membuat proyek CMake dan contoh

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

#### 4. Membangun proyek dan memverifikasi instalasi

Dari direktori proyek, jalankan:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake menyimpan executable Release di `dist/`. Saat Anda menjalankannya dari direktori proyek, ia membuat `hello-world.pdf` di direktori itu. Buka PDF dan pastikan bahwa ia berisi satu halaman dengan “Hello, world!” dalam teks kuning pada latar belakang biru. Tanda air evaluasi muncul kecuali Anda menerapkan lisensi; lihat [Lisensi](/pdf/id/cpp/licensing/) untuk detail.

#### Pemecahan masalah

- **File header atau pustaka tidak ditemukan saat build.** Periksa struktur direktori hasil ekstraksi, lalu bandingkan nama file dengan entri `target_include_directories` dan `target_link_libraries` di file CMake proyek.
- **Pustaka bersama tidak ditemukan saat aplikasi dijalankan.** Jalankan `ldd ./dist/aspose-pdf-example` dan periksa entri yang tidak ditemukan. Untuk build lokal, simpan pustaka hasil ekstraksi di `lib/`. Jika file yang dapat dijalankan diterapkan ke lokasi lain, sertakan pustaka bersama yang diperlukan dan konfigurasikan pemuat agar dapat menemukannya di sistem target.
- **Contoh melaporkan bahwa font tidak ditemukan.** Jalankan `fc-list : family | sort -u` dan pastikan akun yang menjalankan contoh dapat menggunakan Times New Roman atau DejaVu Serif.

## Menginstal Aspose.PDF for C++ di macOS

Gunakan SDK macOS dengan Apple Clang dan CMake untuk membangun aplikasi baris perintah yang menghasilkan PDF satu halaman.

### 1. Menginstal alat build dan memeriksa arsitektur

Ikuti petunjuk Apple untuk [menginstal Xcode Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/), lalu instal CMake 3.18 atau yang lebih baru menggunakan installer dari [halaman unduhan CMake](https://cmake.org/download/) yang mendukung versi macOS Anda.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Gunakan `arm64` untuk build Apple Silicon native atau `x86_64` untuk build Intel. Pada Apple Silicon, jalankan perintah dalam sesi Terminal native untuk membangun untuk `arm64`. Tinjau [persyaratan sistem](/pdf/id/cpp/system-requirements/) untuk rilis SDK Anda. [catatan rilis versi 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) menjelaskan pengenalan dukungan Apple Silicon.

Contoh menggunakan Times New Roman; beralih ke Arial jika diperlukan. Gunakan Font Book agar akun yang menjalankan contoh dapat menggunakan setidaknya salah satu font tersebut.

### 2. Mengunduh dan mengekstrak SDK macOS

Di [halaman rilis Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), pilih versi Anda dan unduh arsip ZIP yang berlabel **macOS**.

Buat direktori proyek. Ekstrak arsip dan letakkan direktori `include/` serta `lib/` di direktori proyek dengan seluruh isinya. Dari direktori proyek, tampilkan daftar pustaka bersama dan arsitektur yang didukung:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifikasi pustaka bersama Aspose.PDF dan CodePorting untuk arsitektur target. Gunakan pustaka universal jika pustaka tersebut juga mendukung arsitektur target. Gunakan file header dan kedua pustaka dari versi SDK yang sama.

### 3. Membuat proyek contoh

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

### 4. Membangun proyek dan memverifikasi instalasi

Dari direktori proyek, ganti kedua placeholder jalur dengan jalur file di `lib/`. Set `CMAKE_OSX_ARCHITECTURES` ke `x86_64` untuk build Intel.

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

CMake menyimpan executable di `dist/`. Saat Anda menjalankannya dari direktori proyek, ia membuat `hello-world.pdf` di direktori itu. Buka PDF dan pastikan bahwa ia berisi satu halaman dengan “Hello, world!” dalam teks kuning pada latar biru. Ikuti [instruksi lisensi](/pdf/id/cpp/licensing/) untuk menerapkan lisensi dan menghapus pembatasan evaluasi.

### Pemecahan masalah

- **Linker melaporkan arsitektur yang tidak kompatibel.** Jalankan `lipo -archs` pada setiap dylib dan pastikan keduanya memuat arsitektur yang diteruskan ke CMake. Gunakan direktori build baru saat beralih arsitektur.
- **macOS menampilkan “Library not loaded.”** Jalankan `otool -L ./dist/aspose-pdf-example` untuk memeriksa jalur dependensi yang tercatat. Pastikan pustaka SDK tersimpan di lokasi yang dikonfigurasi. Jika pustaka yang hilang merupakan dependensi tidak langsung, periksa jalur dependensinya dengan `otool -L`.
- **Contoh: melaporkan bahwa font tidak ditemukan.** Buka Font Book dan pastikan Times New Roman atau Arial terinstal dan aktif.
