---
title: 安装 C++ 库
linktitle: 安装
type: docs
weight: 40
url: /zh/cpp/installation/
description: 安装或更新 Aspose.PDF.Cpp NuGet 包，并为 PDF 处理准备 C++ 项目。
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 安装并引用本机 C++ PDF SDK
Abstract: 通过 NuGet 将 Aspose.PDF for C++ 添加到 Visual Studio 项目，或使用下载的 SDK 分发版。恢复包，配置项目，并使用小的 PDF 示例验证设置。
aliases:
    - "/zh/cpp/work-with-pdf-documents-in-qt/"
---

## 在 Windows 上安装 Aspose.PDF for C++

在将 Aspose.PDF 添加到 C++ 项目时，使用原生的 [Aspose.PDF.Cpp 包](https://www.nuget.org/packages/Aspose.PDF.Cpp/)。

### 使用 NuGet 安装

1. 在 Visual Studio 中打开您的 C++ 项目。
1. 选择 **工具 > NuGet 包管理器 > 包管理器控制台**。
1. 运行以下命令：

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. 恢复包并构建项目。
1. 运行一个小的文档创建示例以验证配置。

要选择特定的发行版，请使用可用的包版本添加 `-Version` 选项。

### 更新现有安装

在 Package Manager Console 中运行以下命令：

```powershell
Update-Package Aspose.PDF.Cpp
```

更新后重新构建并验证应用程序的 PDF 工作流。

### 从发行版安装

从 [Aspose 发布页面](https://releases.aspose.com/pdf/cpp/) 下载合适的 SDK，并使用该发行版提供的说明配置包含路径、库路径和运行时部署。

在部署之前，请检查 [系统要求](/pdf/zh/cpp/system-requirements/) 和 [许可与限制](/pdf/zh/cpp/licensing/)。

## 在 Linux 上安装 Aspose.PDF for C++

Linux SDK ZIP 存档包括头文件、共享库、示例项目和许可证文档。例如，`Aspose.PDF.Cpp.26.11.Linux.zip` 的布局如下（头文件和生成的构建文件已省略）：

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

- **`ReadMe.txt`** 描述了发行版的 Clang 支持、CMake 3.18 最低要求和捆绑示例的字体设置。
- **`include/Aspose.PDF.Cpp/`** 包含 PDF API 头文件。**`include/asposecpplib/`** 包含支持的 C++ 框架头文件。将 `include/` 和 `include/asposecpplib/` 添加到您的项目的 include 路径中，如下面的 CMake 示例所示。
- **`lib/`** 包含适用于 Linux x86-64 的 Aspose.PDF 和 CodePorting 共享库。链接这两个库并使其对运行时加载器可用。请将同一发行版的头文件和库保持在一起。
- **`example/`** 包含一个 CMake 项目和生成 `helloworld.pdf` 与 `helloworld.docx` 的源代码。归档中还包括可执行文件、生成的文档以及位于 `example/build/` 的 CMake 构建产物。请为您的环境重新构建示例，而不是使用其缓存的 CMake 配置。随附的 `build_clang.sh` 脚本会删除并重新创建相对于当前目录的 `build/`，因此仅在保留所需文件后，从 `example/` 运行它。
- **`license/`** 包含最终用户许可协议和第三方声明。这些文档不会激活已购买的许可证；请参阅 [许可](/pdf/zh/cpp/licensing/) 获取激活说明。

以下说明针对 Linux x86-64，并使用一个创建 `hello-world.pdf` 的独立示例。将归档的 `include/` 和 `lib/` 目录解压到与您的项目同级位置，保持其内部结构不变，然后按照下面的 Ubuntu 设置和共享 CMake 步骤进行操作。

### 在 Ubuntu 18.04 上安装

在 Ubuntu 18.04（Bionic Beaver）上，在继续 Linux 示例之前，请准备好 x86-64 环境。选择一个其要求支持此发行版的 SDK 版本；这些命令并不保证与每个 SDK 版本兼容。

安装 Clang 6 和示例的备用字体：

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 默认提供[Clang 6](https://ubuntu.com/developers/docs/reference/availability/llvm/)。如果您的 SDK 发行版需要更高版本的编译器，请安装该受支持的编译器并在下方使用其可执行文件名称。

该发行版的 CMake 3.10 包低于本指南使用的 3.18 最低版本。请从[CMake 官方下载页面](https://cmake.org/download/)中安装 CMake 3.18 或更高版本，选择与 Ubuntu 18.04 兼容的版本和安装方式。确保安装在您的 `PATH` 中，然后检查版本：

```sh
cmake --version
```

继续以下第 2 步和第 3 步，提取 Linux SDK 并创建`CMakeLists.txt`和`src/main.cpp`。DejaVu Serif 足以作为示例的字体备用；安装 Microsoft core fonts 是可选的。

对于第 4 步，请使用单独的构建目录并显式选择已安装的编译器：

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

检查 `ldd` 报告没有库被标记为 `not found`，然后打开 `hello-world.pdf` 并验证步骤 4 中描述的输出。如果某个库需要更新的 GLIBC 或 GLIBCXX 版本，请使用与 Ubuntu 18.04 兼容的 SDK，或切换到该 SDK 支持的操作系统。

### 在 Ubuntu 26.04 上安装

在 Ubuntu 26.04 LTS 上，安装构建工具和示例的回退字体：

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

对于此示例，`uname -m` 必须报告 `x86_64`。项目需要 C++17 支持和 CMake 3.18 或更高版本。Ubuntu 26.04 默认提供 [Clang 21](https://ubuntu.com/developers/docs/reference/availability/llvm/)。在选择编译器之前，请检查 [您的 SDK 版本的需求和发行说明](https://releases.aspose.com/pdf/cpp/)；这些工具的可用性本身并不确认 SDK 对 Ubuntu 26.04 的支持。

示例会尝试使用 Times New Roman，如果不可用则回退到已在上面安装的 DejaVu Serif。可选地，安装 Microsoft 核心字体：

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

完成下面共享设置中的第 2 步和第 3 步，然后使用单独的构建目录构建并运行示例：

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

检查 `ldd` 报告没有库被标记为 `not found`。打开 `hello-world.pdf` 并验证下面第4步中描述的输出。

### Linux 项目的通用配置

在为您的 Ubuntu 版本安装工具后（第1步），使用以下 SDK 布局和示例来针对任一发行版。保持同一 SDK 发行版的头文件和共享库。

#### 2. 将 Linux SDK 添加到您的项目中

在 [Aspose.PDF for C++ 发布页面](https://releases.aspose.com/pdf/cpp/)上，选择您的发行版并下载其 Linux ZIP 存档。

创建一个项目目录并将 ZIP 存档的 `include/` 和 `lib/` 文件夹解压到该目录中。保持两个文件夹内部的目录结构完整。

#### 3. 创建 CMake 项目和示例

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

#### 4. 构建并验证安装

在项目目录下运行：

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake 将 Release 可执行文件保存在 `dist/`。当您从项目目录运行它时，它会在该目录中创建 `hello-world.pdf`。打开 PDF 并确认其中包含一页显示黄色文字 "Hello, world!" 在蓝色背景上。除非您使用许可证，否则会出现评估水印；有关详细信息，请参阅 [许可](/pdf/zh/cpp/licensing/)。

#### 故障排除

- **在构建期间缺少头文件或库。** 检查提取的目录结构，并将文件名与项目的 CMake 文件中的 `target_include_directories` 和 `target_link_libraries` 进行比较。
- **运行时缺少共享库。** 运行 `ldd ./dist/aspose-pdf-example` 并检查是否有未解析的条目。对于本地构建，请将提取的库保存在 `lib/` 中。如果将可执行文件部署到其他位置，请部署所需的共享库并配置加载器以在目标系统上找到它们。
- **示例报告缺少字体。** 运行 `fc-list : family | sort -u` 并检查运行示例的账户是否拥有 Times New Roman 或 DejaVu Serif 字体。

## 在 macOS 上安装 Aspose.PDF for C++

使用带有 Apple Clang 和 CMake 的 macOS SDK 构建生成单页 PDF 的命令行应用程序。

### 1. 安装构建工具并检查您的架构

遵循 Apple 的说明，以 [安装 Xcode 命令行工具](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/)，然后使用来自 [CMake 下载页面](https://cmake.org/download/) 的安装程序安装 CMake 3.18 或更高版本，以支持您的 macOS 版本。

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

使用 `arm64` 进行原生 Apple Silicon 构建，或使用 `x86_64` 进行 Intel 构建。在 Apple Silicon 上，请在原生终端会话中运行命令以构建 `arm64`。检查针对您的 SDK 发行版的 [系统要求](/pdf/zh/cpp/system-requirements/)。[23.8 版发行说明](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) 描述了 Apple Silicon 支持的引入。

示例使用 Times New Roman，并在缺失时回退到 Arial。使用 Font Book 为运行示例的账户提供至少一种此类字体。

### 2. 下载并提取 macOS SDK

在 [Aspose.PDF for C++ 发布页面](https://releases.aspose.com/pdf/cpp/)中，选择您的版本并下载标记为 **macOS** 的 ZIP 存档。

创建一个项目目录。解压存档并将其 `include/` 和 `lib/` 目录放入项目目录中，保留其内容。然后在项目目录下列出共享库及其支持的体系结构：

```sh
find lib -name '*.dylib' -exec file {} \;
```

确定针对目标体系结构的 Aspose.PDF 和 CodePorting 共享库。如果通用库包含该体系结构，也可以使用通用库。保持头文件和两个库来自同一 SDK 发行版。

### 3. 创建示例项目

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

### 4. 构建并验证安装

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

CMake 将可执行文件保存到 `dist/`。当您在项目目录中运行它时，它会在该目录中创建 `hello-world.pdf`。打开 PDF，确认其中包含一页，页面上以蓝色背景的黄色文字显示 “Hello, world!”。遵循 [许可说明](/pdf/zh/cpp/licensing/) 来应用许可证并移除评估限制。

### 故障排除

- **链接器报告了不兼容的架构。** 在每个 dylib 上使用 `lipo -archs`，并检查它们是否都包含传递给 CMake 的架构。在切换架构时使用全新的构建目录。
- **macOS 报告 “Library not loaded.”。** 运行 `otool -L ./dist/aspose-pdf-example` 以检查记录的依赖路径。保持 SDK 库在其配置的位置，并在缺少的库是间接依赖时使用 `otool -L` 检查它们的依赖路径。
- **示例报告缺少字体。** 打开 Font Book 并验证 Times New Roman 或 Arial 已安装且已启用。
