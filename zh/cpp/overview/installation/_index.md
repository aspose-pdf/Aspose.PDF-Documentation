---
title: 安装 C++ 库
linktitle: 安装
type: docs
weight: 40
url: /zh/cpp/installation/
description: 安装或更新 Aspose.PDF.Cpp NuGet 包，并为 PDF 处理准备 C++ 项目。
lastmod: "2026-12-03"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 安装并引用本机 C++ PDF SDK
Abstract: 通过 NuGet 将 Aspose.PDF for C++ 添加到 Visual Studio 项目，或使用下载的 SDK 分发版。恢复包，配置项目，并使用小的 PDF 示例验证设置。
aliases:
    - "/zh/cpp/work-with-pdf-documents-in-qt/"
---

# 在 Windows 上为 C++ 安装 Aspose.PDF for C++

在将 Aspose.PDF 添加到 C++ 项目时，使用原生的 [Aspose.PDF.Cpp package](https://www.nuget.org/packages/Aspose.PDF.Cpp/)。

## 使用 NuGet 安装

1. 在 Visual Studio 中打开您的 C++ 项目。
1. 选择 Tools > NuGet Package Manager > Package Manager Console。
1. 运行以下命令：

```powershell
Install-Package Aspose.PDF.Cpp
```

1. 恢复包并构建项目。
1. 运行一个小的文档创建示例以验证配置。

要选择特定的发布版本，请使用 -Version 选项并指定可用的包版本。

## 更新现有安装

在 Package Manager Console 中运行以下命令：

```powershell
Update-Package Aspose.PDF.Cpp
```

更新后重新构建并验证应用程序的 PDF 工作流。

## 从发行版安装

从 [Aspose releases](https://releases.aspose.com/pdf/cpp/) 下载合适的 SDK，并使用该发行版提供的说明配置包含路径、库路径和运行时部署。

在部署之前，请检查 [系统要求](/pdf/zh/cpp/system-requirements/) 和 [许可与限制](/pdf/zh/cpp/licensing/)。

# 在 Linux 上为 C++ 安装 Aspose.PDF for C++

在项目旁边安装 C++ SDK 的 Aspose.PDF for C++，使用 CMake 链接其共享库，并生成 PDF 以验证设置。以下示例针对 Linux x86-64。

## 1. 安装构建工具和字体

该示例使用支持 C++17 的 Clang 和 CMake 3.18 或更高版本。在 Ubuntu 或 Debian 上，安装构建工具和示例的备用字体：

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

对于此 x86-64 示例，`uname -m` 应报告 `x86_64`。检查您打算使用的 SDK 版本的系统要求和发行说明，尤其是在其他架构上构建时。[Aspose.PDF for C++ 系统要求 ](https://docs.aspose.com/pdf/cpp/system-requirements/)

在运行示例的机器上安装 Microsoft Core Fonts 包。在 Ubuntu 和 Debian 上，该包名为 `ttf-mscorefonts-installer`。它提供 Times New Roman（本示例首先尝试使用）以及 Arial（供应商发布示例使用的字体）。

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

当 Times New Roman 不可用时，此示例将回退到 DejaVu Serif。

## 2. 将 Linux SDK 添加到您的项目中

下载您所选发行版的 C++ Linux ZIP 存档的 Aspose.PDF for C++。[Aspose.PDF for C++ 下载 ](https://releases.aspose.com/pdf/cpp/)

创建一个项目目录并将 ZIP 存档的 `include/` 和 `lib/` 文件夹解压到该目录中。保持两个文件夹内部的目录结构完整。

## 3. 创建 CMake 项目和示例

将此文件保存为 `CMakeLists.txt`，并与 `include/` 和 `lib/` 放在一起。如果您的 SDK 发行版使用不同的共享库文件名，请在 `target_link_libraries` 中更新这两个路径，以匹配 `lib/` 中的文件。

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

在项目目录下运行：

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake 将 Release 可执行文件放置在 `dist/`。程序将 `hello-world.pdf` 写入当前工作目录，在本例中即项目目录。打开 PDF 并确认其中包含一页，页面上有蓝色背景、黄色文字的 “Hello, world!”。在未授权运行时，应用程序会显示评估水印。[Aspose.PDF for C++ 下载 ](https://releases.aspose.com/pdf/cpp/)

## 故障排除

- **在构建期间缺少头文件或库。** 检查提取的目录结构，并将文件名与项目的 CMake 文件中的 `target_include_directories` 和 `target_link_libraries` 进行比较。
- **运行时缺少共享库。** 运行 `ldd ./dist/aspose-pdf-example` 并检查是否有未解析的条目。对于本地构建，请将提取的库保存在 `lib/` 中。如果将可执行文件部署到其他位置，请部署所需的共享库并配置加载器以在目标系统上找到它们。
- **示例报告缺少字体。** 运行 `fc-list : family | sort -u` 并检查运行示例的账户是否拥有 Times New Roman 或 DejaVu Serif 字体。

# 在 macOS 上为 C++ 安装 Aspose.PDF for C++

使用带有 Apple Clang 和 CMake 的 macOS SDK 构建生成单页 PDF 的命令行应用程序。

## 1. 安装构建工具并检查您的架构

安装 Xcode 命令行工具和 CMake 3.18 或更高版本。 [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMake downloads](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

使用 `arm64` 进行原生 Apple Silicon 构建或使用 `x86_64` 进行 Intel 构建。在 Apple Silicon 上，使用原生终端会话运行命令以构建针对 `arm64`。检查您的 SDK 发布的要求。[Aspose.PDF for C++ 系统要求 ](https://docs.aspose.com/pdf/cpp/system-requirements/) · [Aspose Apple Silicon 支持 ](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

示例使用 Times New Roman，并在缺失时回退到 Arial。使用 Font Book 为运行示例的账户提供至少一种此类字体。

## 2. 下载并提取 macOS SDK

下载标记为 **macOS** 的 ZIP 存档，以获取您选择的版本。[Aspose.PDF for C++ 下载 ](https://releases.aspose.com/pdf/cpp/)

创建一个项目目录。解压存档并将其 `include/` 和 `lib/` 目录放入项目目录中，保留其内容。然后在项目目录下列出共享库及其支持的体系结构：

```sh
find lib -name '*.dylib' -exec file {} \;
```

确定针对目标体系结构的 Aspose.PDF 和 CodePorting 共享库。如果通用库包含该体系结构，也可以使用通用库。保持头文件和两个库来自同一 SDK 发行版。

## 3. 创建示例项目

将此文件保存为 `CMakeLists.txt`，位于 `include/` 和 `lib/` 旁边。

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

从项目目录中，将两个占位符路径替换为您在 `lib/` 下识别的实际文件。将 `CMAKE_OSX_ARCHITECTURES` 设置为 `x86_64` 以进行 Intel 构建。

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

可执行文件放置在 `dist/`，并将 `hello-world.pdf` 写入当前工作目录。确认 PDF 包含一页，页面上以蓝色背景的黄色文字显示 “Hello, world!”。SDK 以评估模式运行，直到您应用许可证。[Aspose.PDF for C++ 下载 ](https://releases.aspose.com/pdf/cpp/)

## 故障排除

- **链接器报告了不兼容的架构。** 在每个 dylib 上使用 `lipo -archs`，并检查它们是否都包含传递给 CMake 的架构。在切换架构时使用全新的构建目录。
- **macOS 报告 “Library not loaded.”。** 运行 `otool -L ./dist/aspose-pdf-example` 以检查记录的依赖路径。保持 SDK 库在其配置的位置，并在缺少的库是间接依赖时使用 `otool -L` 检查它们的依赖路径。
- **示例报告缺少字体。** 打开 Font Book 并验证 Times New Roman 或 Arial 已安装且已启用。
