---
title: "C++ライブラリのインストール"
linktitle: "インストール"
type: docs
weight: 40
url: /ja/cpp/installation/
description: "Aspose.PDF.Cpp NuGetパッケージをインストールまたは更新し、PDF処理用のC++プロジェクトを準備します。"
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "ネイティブC++ PDF SDKのインストールと参照"
Abstract: "Visual StudioプロジェクトにAspose.PDF for C++をNuGet経由で追加するか、ダウンロードしたSDK配布物を使用します。パッケージを復元し、プロジェクトを設定したうえで、小さなPDFのサンプルでセットアップを検証してください。"
---

# Windows に Aspose.PDF for C++ のインストール

C++ プロジェクトに Aspose.PDF を追加する際は、ネイティブの [Aspose.PDF.Cpp パッケージ](https://www.nuget.org/packages/Aspose.PDF.Cpp/) を使用します。

## NuGet を使用してインストールする

1. Visual Studio で C++ プロジェクトを開いてください。
1. ツール > NuGet パッケージ マネージャー > パッケージ マネージャー コンソール を選択してください。
1. 次のコマンドを実行します：

```powershell
Install-Package Aspose.PDF.Cpp
```

1. パッケージを復元し、プロジェクトをビルドします。
1. 構成を検証するため、小規模なドキュメント作成の例を実行してください。

特定のリリースを選択するには、-Version オプションに利用可能なパッケージのバージョンを指定します。

## 既存のインストールを更新する

パッケージマネージャーコンソールで次のコマンドを実行します：

```powershell
Update-Package Aspose.PDF.Cpp
```

アプリケーションのPDFワークフローを更新後に再構築および検証する。

## ディストリビューションからインストール

[Aspose リリース](https://releases.aspose.com/pdf/cpp/) から適切な SDK をダウンロードしてください。そのディストリビューションに同梱されている説明書に従って、インクルードパス、ライブラリパス、および実行時のデプロイを設定してください。

デプロイ前に [システム要件](/pdf/ja/cpp/system-requirements/) および [Licensing](/pdf/ja/cpp/licensing/) を確認してください。

# Linux への Aspose.PDF for C++ のインストール

Aspose.PDF for C++ SDK をプロジェクトと共にインストールし、CMake を使用してその共有ライブラリをリンクし、セットアップを検証するために PDF を生成します。以下の例は Linux x86-64 を対象としています。

## 1. ビルドツールおよびフォントのインストール

本例では、C++17 をサポートする Clang および CMake 3.18 以降を使用しています。Ubuntu または Debian では、ビルドツールおよびサンプルのフォールバックフォントを次のようにインストールします：

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

本 x86-64 例において、`uname -m` は `x86_64` を報告する必要があります。使用予定の SDK バージョンのシステム要件およびリリースノートを確認してください。特に、別のアーキテクチャ上でビルドする場合尤为重要です。[Aspose.PDF C++システム要件](https://docs.aspose.com/pdf/ja/cpp/system-requirements/)

サンプルを実行するマシンに Microsoft コアフォントパッケージをインストールします。Ubuntu および Debian では、このパッケージの名前は `ttf-mscorefonts-installer` です。このパッケージは、このサンプルが最初に試行する Times New Roman と、ベンダーのリリース例で使用される Arial を提供します。

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

時間 New Roman が利用できない場合、このサンプルは DejaVu Serif にフォールバックします。

## 2. Linux SDK をプロジェクトに追加する

選択したリリース用の Aspose.PDF for C++ Linux ZIP アーカイブをダウンロードします。[Aspose.PDF（C++ダウンロード用）](https://releases.aspose.com/pdf/cpp/)

プロジェクトディレクトリを作成し、ZIP アーカイブ内の `include/` および `lib/` フォルダーをそのディレクトリに展開します。両フォルダー内のディレクトリ構造はそのまま維持してください。

## 3. CMakeプロジェクトとサンプルの作成

このファイルを`CMakeLists.txt`という名前で保存し、`include/`および`lib/`と同一ディレクトリに配置してください。SDKリリースで使用される共有ライブラリのファイル名が異なる場合は、`target_link_libraries`内の2つのパスを`lib/`内のファイルに合わせて更新してください。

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

`src/`ディレクトリを作成し、このファイルを`src/main.cpp`という名前で保存してください。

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

## 4. ビルドおよびインストールの検証

プロジェクトディレクトリから以下のコマンドを実行してください：

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMakeは、Releaseビルドの実行可能ファイルを`dist/`に配置します。このプログラムは、`hello-world.pdf`をカレントワーキングディレクトリ（この例ではプロジェクトディレクトリです）に書き込みます。PDFを開き、青い背景に黄色の文字で「Hello, world!」という1ページのみ含まれていることを確認してください。ライセンスを持たない状態でアプリケーションを実行した場合、評価用のウォーターマークが表示されることを期待しています。[Aspose.PDF（C++ダウンロード用）](https://releases.aspose.com/pdf/cpp/)

## トラブルシューティング

- **ビルド中にヘッダーファイルまたはライブラリが見つかりません。** 展開されたディレクトリ構造を確認し、プロジェクトのCMakeファイル内にある`target_include_directories`および`target_link_libraries`のファイル名と比較してください。
- **実行時に共有ライブラリが見つかりません。** `ldd ./dist/aspose-pdf-example`を実行し、未解決のエントリがないか確認してください。ローカルビルドの場合、展開したライブラリを`lib/`に保持してください。実行可能ファイルを他の場所にデプロイする場合は、必要な共有ライブラリをデプロイし、ターゲットシステム上でローダーがそれらを検索できるように設定してください。
- **サンプルがフォントが見つからないと報告しています。** `fc-list : family | sort -u`を実行し、Times New RomanまたはDejaVu Serifがサンプルを実行しているアカウントに対して利用可能であることを確認してください。

# macOSにAspose.PDF for C++のインストール

macOS SDKをApple ClangおよびCMakeとともに使用して、1ページのPDFを生成するコマンドラインアプリケーションをビルドする。

## 1. ビルドツールをインストールし、アーキテクチャの確認

XcodeコマンドラインツールおよびCMake 3.18以降をインストールする。 [Appleコマンドラインツール](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMakeのダウンロード](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

ネイティブ Apple Silicon ビルドには `arm64` を、Intel ビルドには `x86_64` を使用してください。Apple Silicon では、`arm64` 向けにビルドするためにネイティブの Terminal セッションでコマンドを実行してください。お使いの SDK リリースの要件を確認してください。[Aspose.PDF C++システム要件](https://docs.aspose.com/pdf/ja/cpp/system-requirements/) · [Aspose Apple Silicon サポート](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

サンプルでは Times New Roman を使用し、フォールバックとして Arial を使用します。Font Book を使用して、サンプルを実行するアカウントに対して、これらのフォントのいずれかを少なくとも 1 つ利用可能にしてください。

## 2. macOS SDK のダウンロードと展開

選択したバージョンに対応する、**macOS** とラベル付けされた ZIP アーカイブをダウンロードしてください。[Aspose.PDF（C++ダウンロード用）](https://releases.aspose.com/pdf/cpp/)

プロジェクトディレクトリを作成します。アーカイブを展開し、その `include/` ディレクトリおよび `lib/` ディレクトリをプロジェクトディレクトリ内に配置し、それぞれの内容を保持してください。プロジェクトディレクトリから、共有ライブラリおよびそのサポートアーキテクチャを一覧表示します。

```sh
find lib -name '*.dylib' -exec file {} \;
```

ターゲットアーキテクチャに合わせたAspose.PDFおよびCodePorting共有ライブラリを特定してください。そのアーキテクチャを含むユニバーサルライブラリも使用可能です。同じSDKリリースからのヘッダーおよび両方のライブラリを保持してください。

## 3. サンプルプロジェクトの作成

このファイルを`include/`および`lib/`と同じ場所に`CMakeLists.txt`という名前で保存してください。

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

`src/`ディレクトリを作成し、このファイルを`src/main.cpp`という名前で保存してください。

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

## 4. ビルドおよびインストールの検証

プロジェクトディレクトリから、`lib/` 以下の実際のファイルと一致するように、2つのプレースホルダーのパスを置き換えてください。Intelビルド用に `CMAKE_OSX_ARCHITECTURES` を `x86_64` に設定してください。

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

実行ファイルは `dist/` に配置され、現在の作業ディレクトリに `hello-world.pdf` を書き込みます。PDF に、「Hello, world!」という黄色のテキストが青い背景に表示された1ページが含まれていることを確認してください。SDKはライセンスを適用するまでは評価モードで実行されます。[Aspose.PDF（C++ダウンロード用）](https://releases.aspose.com/pdf/cpp/)

## トラブルシューティング

- **リンカーが互換性のないアーキテクチャを報告する場合。** 各 dylib に対して `lipo -archs` を実行し、どちらにも CMake に指定したアーキテクチャが含まれることを確認してください。アーキテクチャを切り替えるときは、新しいビルドディレクトリを使用してください。
- **macOS が「Library not loaded.」と報告する場合。** `otool -L ./dist/aspose-pdf-example` を実行し、記録されている依存ライブラリのパスを確認してください。SDK ライブラリは設定済みの場所に置いてください。見つからないライブラリが間接的な依存関係の場合は、`otool -L` で依存ライブラリのパスを確認してください。
- **サンプルがフォントの不足を報告する場合。** Font Book を開き、Times New Roman または Arial がインストールされ、有効になっていることを確認してください。
