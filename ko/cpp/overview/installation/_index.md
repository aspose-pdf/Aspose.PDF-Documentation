---
title: C++ 라이브러리 설치
linktitle: 설치
type: docs
weight: 40
url: /ko/cpp/installation/
description: Aspose.PDF.Cpp NuGet 패키지를 설치하거나 업데이트하고, PDF 처리를 위한 C++ 프로젝트를 준비합니다.
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: 네이티브 C++ PDF SDK 설치 및 참조
Abstract: Visual Studio 프로젝트에 NuGet을 통해 Aspose.PDF for C++를 추가하거나 다운로드한 SDK 배포판을 사용합니다. 패키지를 복원하고 프로젝트를 구성한 다음, 간단한 PDF 예제로 설정을 확인합니다.
---

# Windows에 Aspose.PDF for C++ 설치

C++ 프로젝트에 Aspose.PDF를 추가할 때는 기본 [Aspose.PDF.Cpp 패키지](https://www.nuget.org/packages/Aspose.PDF.Cpp/)를 사용하세요.

## NuGet로 설치하기

1. Visual Studio에서 C++ 프로젝트를 여세요.
1. 도구 > NuGet 패키지 관리자 > 패키지 관리자 콘솔을 선택합니다.
1. 다음 명령을 실행하세요.

```powershell
Install-Package Aspose.PDF.Cpp
```

1. 패키지를 복원하고 프로젝트를 빌드합니다.
1. 구성을 확인하려면 간단한 문서 생성 예제를 실행하세요.

특정 릴리스를 선택하려면 사용 가능한 패키지 버전과 함께 -Version 옵션을 추가하세요.

## 기존 설치 업데이트

패키지 관리자 콘솔에서 다음 명령을 실행하세요.

```powershell
Update-Package Aspose.PDF.Cpp
```

업데이트 후 애플리케이션의 PDF 워크플로우를 다시 빌드하고 확인하세요.

## 배포판에서 설치

[Aspose 릴리스](https://releases.aspose.com/pdf/cpp/)에서 적합한 SDK를 다운로드합니다. 해당 배포판의 설명서에 따라 포함 경로, 라이브러리 경로 및 런타임 배포를 구성합니다.

배포 전에 [시스템 요구 사항](/pdf/ko/cpp/system-requirements/) 및 [Licensing](/pdf/ko/cpp/licensing/)을 검토하십시오.

# Linux에 Aspose.PDF for C++ 설치

프로젝트와 함께 Aspose.PDF for C++ SDK를 설치하고, CMake로 공유 라이브러리를 링크한 다음, 설정을 확인하기 위해 PDF를 생성합니다. 아래 예제는 Linux x86-64를 대상으로 합니다.

## 1. 빌드 도구 및 글꼴 설치

예제는 C++17을 지원하는 Clang 및 CMake 3.18 이상을 사용합니다. Ubuntu 또는 Debian에서는 빌드 도구와 예제에서 사용할 대체 글꼴을 설치하세요.

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

이 x86-64 예제에서 `uname -m`은 `x86_64`를 출력해야 합니다. SDK 버전의 시스템 요구 사항 및 릴리스 노트를 확인하세요. 특히 다른 아키텍처에서 빌드할 때는 주의가 필요합니다. [C++ 시스템 요구 사항 관련 Aspose.PDF](https://docs.aspose.com/pdf/ko/cpp/system-requirements/)

샘플을 실행하는 머신에 Microsoft Core Fonts 패키지를 설치하세요. Ubuntu 및 Debian에서는 이 패키지의 이름은 `ttf-mscorefonts-installer`입니다. 이 패키지는 이 샘플이 우선적으로 시도하는 Times New Roman과 벤더의 릴리스 예제에서 사용하는 Arial 글꼴을 제공합니다.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Times New Roman을 사용할 수 없는 경우 이 샘플은 DejaVu Serif로 대체됩니다.

## 2. Linux SDK를 프로젝트에 추가하기

선택한 릴리스의 Aspose.PDF for C++ Linux ZIP 아카이브를 다운로드합니다. [C++ 다운로드용 Aspose.PDF](https://releases.aspose.com/pdf/cpp/)

프로젝트 디렉터리를 생성한 다음, ZIP 아카이브의 `include/` 및 `lib/` 폴더를 해당 디렉터리로 추출합니다. 두 폴더의 내부 디렉터리 구조를 그대로 유지합니다.

## 3. CMake 프로젝트 및 샘플 생성

이 파일을 `CMakeLists.txt`로 저장하고, `include/` 및 `lib/`와 같은 디렉터리에 위치시킵니다. SDK 릴리스에서 사용하는 공유 라이브러리 파일명이 다르면, `target_link_libraries` 내 두 경로를 `lib/`의 실제 파일명에 맞게 수정합니다.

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

`src/` 디렉터리를 생성하고 이 파일을 `src/main.cpp`로 저장합니다.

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

## 4. 빌드 및 설치 확인

프로젝트 디렉터리에서 다음을 실행합니다.

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake는 Release 실행 파일을 `dist/`에 생성합니다. 프로그램은 현재 작업 디렉터리(이 예제에서는 프로젝트 디렉터리)에 `hello-world.pdf`를 작성합니다. PDF 파일을 열고, 노란색 텍스트로 "Hello, world!"가 파란 배경에 표시된 단일 페이지가 포함되어 있는지 확인합니다."가 파란 배경에 표시된 단일 페이지가 포함되어 있는지 확인합니다."파란 배경에 표시된 단일 페이지가 포함되어 있는지 확인합니다. 라이선스 없이 애플리케이션을 실행하면 평가용 워터마크가 표시됩니다. [C++ 다운로드용 Aspose.PDF](https://releases.aspose.com/pdf/cpp/)

## 문제 해결

- **빌드 중 헤더 또는 라이브러리가 누락되었습니다.** 추출된 디렉터리 구조를 확인하고, 프로젝트의 CMake 파일에 있는 `target_include_directories` 및 `target_link_libraries`와 파일 이름을 비교해 보세요.
- **실행 시 공유 라이브러리가 누락되었습니다.ldd ./dist/aspose-pdf-example`를 실행해 해소되지 않은 항목을 확인하세요. 로컬 빌드의 경우, 추출된 라이브러리를 `lib/`에 유지하세요. 실행 파일을 다른 위치에 배포하는 경우, 필요한 공유 라이브러리도 함께 배포하고 대상 시스템에서 로더가 해당 라이브러리를 찾을 수 있도록 구성하세요.
- **샘플에서 폰트 누락 오류가 보고되었습니다.** `fc-list : family | sort -u`를 실행해 샘플을 실행하는 계정에 Times New Roman 또는 DejaVu Serif 폰트가 설치되어 있는지 확인하세요.

# macOS에 Aspose.PDF for C++ 설치하기

macOS SDK를 Apple Clang 및 CMake와 함께 사용하여 한 페이지짜리 PDF를 생성하는 명령줄 애플리케이션 빌드하기

## 1. 빌드 도구 설치 및 아키텍처 확인하기

Xcode Command Line Tools와 CMake 3.18 이상을 설치합니다. [Apple 명령줄 도구](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMake 다운로드](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Apple Silicon용 네이티브 빌드에는 `arm64`를, Intel용 빌드에는 `x86_64`를 사용하세요. Apple Silicon에서 `arm64`를 대상으로 빌드하려면 네이티브 Terminal 세션에서 명령을 실행하세요. 사용하는 SDK 릴리스의 요구 사항을 확인하세요. [C++ 시스템 요구 사항 관련 Aspose.PDF](https://docs.aspose.com/pdf/ko/cpp/system-requirements/) · [Aspose Apple Silicon 지원](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

이 샘플은 타임즈 뉴 로만(Times New Roman) 글꼴을 사용하며, 필요 시 Arial 글꼴로 대체됩니다. 샘플을 실행하는 계정에서 이 글꼴 중 최소 하나를 사용할 수 있도록 Font Book을 사용해 설치하세요.

## 2. macOS SDK 다운로드 및 추출

선택한 버전에 해당하는 **macOS** 라벨이 붙은 ZIP 아카이브를 다운로드하세요. [C++ 다운로드용 Aspose.PDF](https://releases.aspose.com/pdf/cpp/)

프로젝트 디렉토리를 생성하세요. 아카이브를 추출한 뒤, `include/` 및 `lib/` 디렉토리를 프로젝트 디렉토리로 이동시키고 내용을 보존하세요. 프로젝트 디렉토리에서 공유 라이브러리와 이들이 지원하는 아키텍처를 나열하세요:

```sh
find lib -name '*.dylib' -exec file {} \;
```

대상 아키텍처에 맞는 Aspose.PDF 및 CodePorting 공유 라이브러리를 식별하세요. 해당 아키텍처를 포함하는 유니버설 라이브러리도 사용할 수 있습니다. 헤더와 두 라이브러리는 동일한 SDK 릴리스에서 가져온 항목을 유지하세요.

## 3. 샘플 프로젝트 생성

이 파일을 `CMakeLists.txt`로 저장하고, `include/` 및 `lib/` 옆에 두세요.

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

`src/` 디렉터리를 생성하고 이 파일을 `src/main.cpp`로 저장합니다.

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

## 4. 빌드 및 설치 확인

프로젝트 디렉터리에서 두 자리 표시자 경로를 `lib/` 아래의 실제 파일 경로로 바꾸세요. Intel용으로 빌드하려면 `CMAKE_OSX_ARCHITECTURES`를 `x86_64`로 설정하세요.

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

실행 파일은 `dist/`에 생성되며 현재 작업 디렉터리에 `hello-world.pdf`를 씁니다. PDF가 한 페이지이고 파란색 배경에 노란색 텍스트로 “Hello, world!”가 표시되는지 확인하세요. 라이선스를 적용하기 전까지 SDK는 평가 모드로 실행됩니다. [C++ 다운로드용 Aspose.PDF](https://releases.aspose.com/pdf/cpp/)

## 문제 해결

- **링커가 호환되지 않는 아키텍처를 보고하는 경우.** 각 dylib에서 `lipo -archs`를 실행하고 두 라이브러리 모두 CMake에 지정한 아키텍처를 포함하는지 확인하세요. 아키텍처를 전환할 때는 새 빌드 디렉터리를 사용하세요.
- **macOS에서 “Library not loaded.” 오류가 발생하면** `otool -L ./dist/aspose-pdf-example`를 실행해 기록된 종속 라이브러리 경로를 확인하세요. SDK 라이브러리는 설정된 위치에 두세요. 찾을 수 없는 라이브러리가 간접 종속성이면 `otool -L`로 경로를 확인하세요.
- **샘플에서 누락된 폰트를 보고합니다.** 폰트북을 열어 Times New Roman 또는 Arial이 설치되어 있고 활성화되어 있는지 확인하십시오.
