---
title: Install the C++ library
linktitle: Installation
type: docs
weight: 40
url: /cpp/installation/
description: Install or update the Aspose.PDF.Cpp NuGet package and prepare a C++ project for PDF processing.
lastmod: "2026-11-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Install and Reference the Native C++ PDF SDK
Abstract: Add Aspose.PDF for C++ to a Visual Studio project through NuGet or use a downloaded SDK distribution. Restore the package, configure the project, and verify the setup with a small PDF example.
---

# Install Aspose.PDF for C++ on Windows

Use the native [Aspose.PDF.Cpp package](https://www.nuget.org/packages/Aspose.PDF.Cpp/) when adding Aspose.PDF to a C++ project.

## Install with NuGet

1. Open your C++ project in Visual Studio.
1. Select Tools > NuGet Package Manager > Package Manager Console.
1. Run the following command:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Restore packages and build the project.
1. Run a small document-creation example to verify the configuration.

To select a specific release, add the -Version option with an available package version.

## Update an existing installation

Run the following command in Package Manager Console:

```powershell
Update-Package Aspose.PDF.Cpp
```

Rebuild and verify the application's PDF workflows after updating.

## Install from a distribution

Download a suitable SDK from [Aspose releases](https://releases.aspose.com/pdf/cpp/). Configure include paths, library paths, and runtime deployment using the instructions supplied with that distribution.

Review [System Requirements](/pdf/cpp/system-requirements/) and [Licensing](/pdf/cpp/licensing/) before deployment.

# Install Aspose.PDF for C++ on Linux

Install the Aspose.PDF for C++ SDK alongside your project, link its shared libraries with CMake, and generate a PDF to verify the setup. The example below targets Linux x86-64.

## 1. Install the build tools and a font

The example uses Clang with C++17 support and CMake 3.18 or later. On Ubuntu or Debian, install the build tools and the sample’s fallback font:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

For this x86-64 example, `uname -m` should report `x86_64`. Check the system requirements and release notes for the SDK version you intend to use, especially when building on another architecture. [Aspose.PDF for C++ system requirements](https://docs.aspose.com/pdf/cpp/system-requirements/)

Install the Microsoft core fonts package on the machine that runs the sample. On Ubuntu and Debian, the package is named `ttf-mscorefonts-installer`. It provides Times New Roman, which this sample tries first, and Arial, which the vendor’s release example uses.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

This sample falls back to DejaVu Serif when Times New Roman is unavailable.

## 2. Add the Linux SDK to your project

Download the Aspose.PDF for C++ Linux ZIP archive for your chosen release. [Aspose.PDF for C++ downloads](https://releases.aspose.com/pdf/cpp/)

Create a project directory and extract the ZIP archive’s `include/` and `lib/` folders into it. Keep the directory structure inside both folders intact.

## 3. Create the CMake project and sample

Save this file as `CMakeLists.txt` alongside `include/` and `lib/`. If your SDK release uses different shared library filenames, update the two paths in `target_link_libraries` to match the files in `lib/`.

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

Create a `src/` directory and save this file as `src/main.cpp`.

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

## 4. Build and verify the installation

From the project directory, run:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake puts the Release executable in `dist/`. The program writes `hello-world.pdf` to the current working directory, which is the project directory in this example. Open the PDF and confirm it contains a single page with “Hello, world!” in yellow text on a blue background. An evaluation watermark is expected when the application runs without a license. [Aspose.PDF for C++ downloads](https://releases.aspose.com/pdf/cpp/)

## Troubleshooting

- **A header or library is missing during the build.** Check the extracted directory structure and compare the filenames with `target_include_directories` and `target_link_libraries` in the project’s CMake file.
- **A shared library is missing at runtime.** Run `ldd ./dist/aspose-pdf-example` and check for unresolved entries. For the local build, keep the extracted libraries in `lib/`. If you deploy the executable elsewhere, deploy the required shared libraries and configure the loader to find them on the target system.
- **The sample reports a missing font.** Run `fc-list : family | sort -u` and check that Times New Roman or DejaVu Serif is available to the account running the sample.

# Install Aspose.PDF for C++ on macOS

Use the macOS SDK with Apple Clang and CMake to build a command-line application that generates a one-page PDF.

## 1. Install the build tools and check your architecture

Install the Xcode Command Line Tools and CMake 3.18 or later. [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMake downloads](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Use `arm64` for a native Apple Silicon build or `x86_64` for an Intel build. On Apple Silicon, run the commands in a native Terminal session to build for `arm64`. Check the requirements for your SDK release. [Aspose.PDF for C++ system requirements](https://docs.aspose.com/pdf/cpp/system-requirements/) · [Aspose Apple Silicon support](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

The sample uses Times New Roman and falls back to Arial. Use Font Book to make at least one of these fonts available to the account running the sample.

## 2. Download and extract the macOS SDK

Download the ZIP archive labeled **macOS** for your chosen version. [Aspose.PDF for C++ downloads](https://releases.aspose.com/pdf/cpp/)

Create a project directory. Extract the archive and put its `include/` and `lib/` directories in the project directory, preserving their contents. From the project directory, list the shared libraries and their supported architectures:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identify the Aspose.PDF and CodePorting shared libraries for your target architecture. Universal libraries can also be used if they include that architecture. Keep the headers and both libraries from the same SDK release.

## 3. Create the sample project

Save this file as `CMakeLists.txt` next to `include/` and `lib/`.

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

Create a `src/` directory and save this file as `src/main.cpp`.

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

## 4. Build and verify the installation

From the project directory, replace the two placeholder paths with the actual files you identified under `lib/`. Set `CMAKE_OSX_ARCHITECTURES` to `x86_64` for an Intel build.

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

The executable goes in `dist/` and writes `hello-world.pdf` to the current working directory. Confirm that the PDF contains one page with “Hello, world!” in yellow text on a blue background. The SDK runs in evaluation mode until you apply a license. [Aspose.PDF for C++ downloads](https://releases.aspose.com/pdf/cpp/)

## Troubleshooting

- **The linker reports an incompatible architecture.** Use `lipo -archs` on each dylib and check that both contain the architecture passed to CMake. Use a fresh build directory when switching architectures.
- **macOS reports “Library not loaded.”** Run `otool -L ./dist/aspose-pdf-example` to inspect the recorded dependency paths. Keep the SDK libraries in their configured locations and inspect their dependency paths with `otool -L` if the missing library is an indirect dependency.
- **The sample reports a missing font.** Open Font Book and verify that Times New Roman or Arial is installed and enabled.
