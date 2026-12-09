---
title: "安装 C++ 库"
linktitle: "安装"
type: docs
weight: 40
url: /zh/cpp/installation/
description: "安装或更新 Aspose.PDF.Cpp NuGet 包，并为 PDF 处理准备一个 C++ 项目。"
lastmod: "2026-12-09"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "安装并参考原生 C++ PDF SDK"
Abstract: "通过 NuGet 将 Aspose.PDF for C++ 添加到 Visual Studio 项目中，或使用已下载的 SDK 分发版。恢复包，配置项目，并使用一个简单的 PDF 示例验证设置。"
---

# 在 Windows 上安装 Aspose.PDF for C++

在将 Aspose.PDF 添加到 C++ 项目时使用原生 [Aspose.PDF.Cpp 包](https://www.nuget.org/packages/Aspose.PDF.Cpp/)。

## 使用 NuGet 安装

1. 在 Visual Studio 中打开您的 C++ 项目。
1. 选择 工具 > NuGet 包管理器 > 包管理器控制台。
1. 运行以下命令：

```powershell
Install-Package Aspose.PDF.Cpp
```

1. 恢复包并构建项目。
1. 运行一个小型文档创建示例以验证配置。

要选择特定版本，请使用 -Version 选项并指定可用的包版本。

## 更新现有安装

在程序包管理器控制台中运行以下命令：

```powershell
Update-Package Aspose.PDF.Cpp
```

更新后，重新构建并验证应用程序的 PDF 工作流。

## 从发行版安装

从 [Aspose 发布](https://releases.aspose.com/pdf/cpp/) 下载合适的 SDK。依据该发行版附带的说明，配置包含路径、库路径及运行时部署。

部署前请查阅 [系统要求](/pdf/zh/cpp/system-requirements/) 和 [许可](/pdf/zh/cpp/licensing/)。

# 在 Linux 上安装 Aspose.PDF for C++

将 Aspose.PDF for C++ SDK 与您的项目一同安装，使用 CMake 链接其共享库，并生成一个 PDF 以验证配置是否正确。以下示例针对 Linux x86-64 平台。

## 1. 安装构建工具及字体

本示例使用支持 C++17 的 Clang 以及 CMake 3.18 或更高版本。在 Ubuntu 或 Debian 上，安装构建工具及示例的备用字体：

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

对于此 x86-64 示例，`uname -m` 应返回 `x86_64`。请检查您计划使用的 SDK 版本的系统要求和发行说明，特别是在其他架构上进行构建时。[Aspose.PDF（C++ 系统要求）](https://docs.aspose.com/pdf/zh/cpp/system-requirements/)

在运行该示例的机器上安装 Microsoft 核心字体包。在 Ubuntu 和 Debian 上，该软件包名为 `ttf-mscorefonts-installer`。它提供了 Times New Roman（本示例首先尝试使用）和 Arial（厂商示例中使用）字体。

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

当 Times New Roman 不可用时，本示例将回退至 DejaVu Serif 字体。

## 2. 将 Linux SDK 添加到您的项目中

下载适用于您所选发行版的 Aspose.PDF for C++ Linux ZIP 归档文件。[Aspose.PDF 的 C++ 下载](https://releases.aspose.com/pdf/cpp/)

创建一个项目目录，并将 ZIP 归档中的 `include/` 和 `lib/` 文件夹提取到该目录中。请保持这两个文件夹内部的目录结构不变。

## 3. 创建 CMake 项目和示例

将此文件保存为 `CMakeLists.txt`，与 `include/` 和 `lib/` 放在同一目录下。如果您的 SDK 发行版使用了不同的共享库文件名，请更新 `target_link_libraries` 中的两个路径，使其与 `lib/` 中的文件匹配。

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

创建一个 `src/` 目录，并将此文件保存为 `src/main.cpp`。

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

## 4. 构建并验证安装

从项目目录中运行：

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake 将 Release 可执行文件放置在 `dist/`。程序将 `hello-world.pdf` 写入当前工作目录，本示例中即为项目目录。打开 PDF，确认其中包含一个页面，页面背景为蓝色，文字为黄色，内容为“Hello, world!”。若应用程序未获得许可证，则运行时应显示评估水印。[Aspose.PDF 的 C++ 下载](https://releases.aspose.com/pdf/cpp/)

## 故障排除

- **构建过程中缺少头文件或库。** 检查解压后的目录结构，并将文件名与项目 CMake 文件中的 `target_include_directories` 和 `target_link_libraries` 进行对比。
- **运行时缺少共享库。** 运行 `ldd ./dist/aspose-pdf-example` 并检查是否存在未解析的条目。对于本地构建，请将提取的库保留在 `lib/`。若将可执行文件部署至其他位置，请同时部署所需共享库，并配置加载器以便在目标系统上找到它们。
- **示例报告缺少字体。** 运行 `fc-list : family | sort -u` 并确认 Times New Roman 或 DejaVu Serif 字体对运行示例的账户可用。

# 在 macOS 上安装 Aspose.PDF for C++

使用 macOS SDK、Apple Clang 和 CMake 构建一个生成单页 PDF 的命令行应用程序。

## 1. 安装构建工具并检查您的架构

安装 Xcode 命令行工具和 CMake 3.18 或更高版本。[Apple 命令行工具](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMake 下载](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

使用 `arm64` 构建原生 Apple Silicon 版本，或使用 `x86_64` 构建 Intel 版本。在 Apple Silicon 上，请在原生终端会话中运行命令以构建针对 `arm64` 的版本。请检查您所选 SDK 版本的要求。[Aspose.PDF（C++ 系统要求）](https://docs.aspose.com/pdf/zh/cpp/system-requirements/) · [Aspose Apple Silicon 支持](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

示例使用 Times New Roman 字体，并在该字体不可用时回退到 Arial。请使用 Font Book 确保运行示例的账户至少能访问其中一个字体。

## 2. 下载并解压 macOS SDK

下载标记为 **macOS** 的 ZIP 归档文件，对应您选择的版本。[Aspose.PDF 的 C++ 下载](https://releases.aspose.com/pdf/cpp/)

创建一个项目目录。解压归档文件，并将其中的 `include/` 和 `lib/` 目录放入项目目录中，同时保留其内容。从项目目录中列出共享库及其支持的架构：

```sh
find lib -name '*.dylib' -exec file {} \;
```

识别针对您的目标架构的 Aspose.PDF 和 CodePorting 共享库。如果通用库包含该架构，也可以使用它们。请保留来自同一 SDK 版本的头文件和两个库。

## 3. 创建示例项目

将此文件保存为 `CMakeLists.txt`，并放在 `include/` 和 `lib/` 旁边。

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

创建一个 `src/` 目录，并将此文件保存为 `src/main.cpp`。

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

## 4. 构建并验证安装

从项目目录中，将两个占位符路径替换为您在 `lib/` 下识别的实际文件。对于 Intel 构建，请将 `CMAKE_OSX_ARCHITECTURES` 设置为 `x86_64`。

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

可执行文件将放入 `dist/`，并在当前工作目录中写入 `hello-world.pdf`。请确认 PDF 包含一页，其背景为蓝色，文字为黄色，内容为 “Hello, world!”。SDK 在您应用许可证之前处于评估模式。[Aspose.PDF 的 C++ 下载](https://releases.aspose.com/pdf/cpp/)

## 故障排除

- **链接器报告不兼容的架构。** 对每个 dylib 使用 `lipo -archs`，并确认两者均包含传递给 CMake 的架构。在切换架构时，请使用新的构建目录。
- **macOS 报告 “Library not loaded.”** 运行 `otool -L ./dist/aspose-pdf-example` 以检查记录的依赖路径。请保留 SDK 库在其配置位置，并使用 `otool -L` 检查其依赖路径，如果缺失的库是间接依赖项。
- **该示例报告缺少字体。** 打开字体簿并验证是否已安装并启用 Times New Roman 或 Arial。
