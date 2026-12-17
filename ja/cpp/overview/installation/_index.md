---
title: "C++ライブラリのインストール"
linktitle: "インストール"
type: docs
weight: 40
url: /ja/cpp/installation/
description: "Aspose.PDF.Cpp NuGetパッケージをインストールまたは更新し、PDF処理用のC++プロジェクトを準備します。"
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "ネイティブC++ PDF SDKのインストールと参照."
Abstract: "Visual StudioプロジェクトにAspose.PDF for C++をNuGet経由で追加するか、ダウンロードしたSDK配布物を使用します。パッケージを復元し、プロジェクトを設定したうえで、小さなPDFのサンプルでセットアップを検証してください。"
---

## Windows への Aspose.PDF for C++ のインストール

C++ プロジェクトに Aspose.PDF を追加する際は、ネイティブの [Aspose.PDF.Cpp パッケージ](https://www.nuget.org/packages/Aspose.PDF.Cpp/) を使用します。

### NuGet を使用してインストールする

1. Visual Studio で C++ プロジェクトを開きます。
1. 選択 **ツール > NuGet パッケージマネージャ > パッケージマネージャ コンソール**。
1. 次のコマンドを実行します：

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. パッケージを復元し、プロジェクトをビルドします。
1. 構成を検証するため、小規模なドキュメント作成の例を実行してください。

特定のリリースを選択するには、利用可能なパッケージ バージョンとともに `-Version` オプションを追加します。

### 既存のインストールを更新する

パッケージマネージャーコンソールで次のコマンドを実行します：

```powershell
Update-Package Aspose.PDF.Cpp
```

更新後、アプリケーションのPDFワークフローを再構築し、検証します。

### ディストリビューションからインストール

[Aspose リリース](https://releases.aspose.com/pdf/cpp/) から適切な SDK をダウンロードします。そのディストリビューションに同梱されている説明書に従って、インクルードパス、ライブラリパス、および実行時のデプロイを設定してください。

デプロイ前に [システム要件](/pdf/ja/cpp/system-requirements/) と [ライセンス](/pdf/ja/cpp/licensing/) を確認してください。

## Linux への Aspose.PDF for C++ のインストール

Linux SDK の ZIP アーカイブには、ヘッダー、共有ライブラリ、サンプルプロジェクト、ライセンス ドキュメントが含まれます。たとえば、`Aspose.PDF.Cpp.26.11.Linux.zip` には次のレイアウトがあります（ヘッダーファイルと生成されたビルドファイルは省略しています）：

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

- **`ReadMe.txt`** は、リリースの Clang サポート、CMake 3.18 以上の最低バージョン、そして同梱サンプルのフォント設定について説明しています。
- **`include/Aspose.PDF.Cpp/`** には PDF API ヘッダーが含まれています。**`include/asposecpplib/`** にはサポートする C++ フレームワーク ヘッダーが含まれています。以下の CMake 例に示すように、`include/` と `include/asposecpplib/` の両方をプロジェクトのインクルード パスに追加してください。
- **`lib/`** には Linux x86-64 用の Aspose.PDF と CodePorting の共有ライブラリが含まれています。両方のライブラリをリンクし、ランタイム ローダーが利用できるようにしてください。同じリリースのヘッダーとライブラリは一緒に保管してください。
- **`example/`** には CMake プロジェクトとソースコードが含まれており、`helloworld.pdf` と `helloworld.docx` を作成します。アーカイブには実行可能ファイル、生成されたドキュメント、そして `example/build/` の CMake ビルドアーティファクトも含まれています。キャッシュされた CMake 設定を再利用せず、環境に合わせてサンプルを再ビルドしてください。バンドルされた `build_clang.sh` スクリプトは、カレントディレクトリに対して相対的に `build/` を削除し再作成しますので、必要なファイルを保存した後にのみ `example/` から実行してください。
- **`license/`** にはエンドユーザー使用許諾契約書とサードパーティの通知が含まれています。これらのドキュメントは購入したライセンスを有効化するものではありません。有効化手順については [ライセンス](/pdf/ja/cpp/licensing/) を参照してください。

以下の手順は Linux x86-64 を対象とし、`hello-world.pdf` を作成する別個のサンプルを使用します。アーカイブの `include/` および `lib/` ディレクトリをプロジェクトと同じ場所に展開し、内部構造を保持した上で、以下の Ubuntu 設定および共有 CMake 手順に従ってください。

### Ubuntu 18.04 へのインストール

Ubuntu 18.04 (Bionic Beaver) では、Linux サンプルを続行する前に x86-64 環境を準備してください。このディストリビューションをサポートする要件を満たす SDK リリースを選択します; これらのコマンドはすべての SDK リリースとの互換性を保証するものではありません。

Clang 6 とサンプルのフォールバックフォントをインストールします:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 はデフォルトで[Clang 6](https://ubuntu.com/developers/docs/reference/availability/llvm/) を提供します。SDK リリースが新しいコンパイラを必要とする場合は、サポートされているそのコンパイラをインストールし、以下でその実行ファイル名を使用してください。

このディストリビューションの CMake 3.10 パッケージは、本ガイドで使用されている最低バージョン 3.18 より古いです。Ubuntu 18.04 と互換性のあるバージョンとインストール方法を選択して、[公式 CMake ダウンロード](https://cmake.org/download/) から CMake 3.18 以降をインストールしてください。インストール先が`PATH`にあることを確認し、バージョンをチェックします:

```sh
cmake --version
```

以下のステップ 2 と 3 を続行して Linux SDK を抽出し、`CMakeLists.txt` と `src/main.cpp` を作成します。サンプルのフォントフォールバックには DejaVu Serif で十分です；Microsoft コアフォントのインストールは任意です。

ステップ 4 では、別のビルドディレクトリを使用し、インストールされたコンパイラを明示的に選択してください：

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

`ldd` がライブラリを `not found` として報告しないことを確認し、次に `hello-world.pdf` を開いて手順4で説明された出力を検証してください。ライブラリが新しい GLIBC または GLIBCXX バージョンを必要とする場合は、Ubuntu 18.04 と互換性のある SDK を使用するか、その SDK がサポートするオペレーティングシステムに移行してください。

### Ubuntu 26.04 へのインストール

Ubuntu 26.04 LTS で、ビルドツールとサンプルのフォールバックフォントをインストールします：

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

この例では、`uname -m` が `x86_64` を報告する必要があります。プロジェクトは C++17 のサポートと CMake 3.18 以降が必要です。Ubuntu 26.04 はデフォルトで [Clang 21](https://ubuntu.com/developers/docs/reference/availability/llvm/) を提供します。コンパイラを選択する前に、[使用する SDK バージョンの要件とリリースノート](https://releases.aspose.com/pdf/cpp/) を確認してください。これらのツールが利用可能であることだけでは、Ubuntu 26.04 に対する SDK のサポートが確認できるわけではありません。

サンプルは Times New Roman を試み、上記でインストールされた DejaVu Serif にフォールバックします。必要に応じて、Microsoft コア フォントをインストールしてください：

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

以下の共有セットアップで手順2と3を完了し、別のビルドディレクトリでサンプルをビルドして実行してください：

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

`ldd` がライブラリを `not found` として報告しないことを確認してください。`hello-world.pdf` を開き、以下のステップ4で説明されている出力を検証してください。

### Linux プロジェクトの共通設定

Ubuntu バージョン用のツールをインストールした後（ステップ1）、以下の SDK レイアウトとサンプルをいずれかのディストリビューションで使用してください。同じ SDK リリースのヘッダーと共有ライブラリはそのまま保持してください。

#### 2. Linux SDK をプロジェクトに追加する

[Aspose.PDF for C++ のリリースページ](https://releases.aspose.com/pdf/cpp/) でリリースを選択し、その Linux ZIP アーカイブをダウンロードしてください。

プロジェクトディレクトリを作成し、ZIP アーカイブ内の `include/` と `lib/` フォルダーをそのディレクトリに展開します。両フォルダー内のディレクトリ構造はそのまま維持してください。

#### 3. CMake プロジェクトとサンプルの作成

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

#### 4. ビルドおよびインストールの検証

プロジェクトディレクトリから以下のコマンドを実行してください：

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake は Release 実行ファイルを `dist/` に保存します。プロジェクトディレクトリから実行すると、`hello-world.pdf` がそのディレクトリに作成されます。PDF を開き、青い背景に黄色のテキストで「Hello, world!」が記載されたページが 1 ページ含まれていることを確認してください。ライセンスを適用しない限り評価用の透かしが表示されます。詳細は [ライセンス](/pdf/ja/cpp/licensing/) を参照してください。

#### トラブルシューティング

- **ビルド中にヘッダーファイルまたはライブラリが見つかりません。** 展開されたディレクトリ構造を確認し、プロジェクトのCMakeファイル内の`target_include_directories`および`target_link_libraries`のファイル名と比較してください。
- **実行時に共有ライブラリが見つかりません。** `ldd ./dist/aspose-pdf-example`を実行し、未解決のエントリがないか確認してください。ローカルビルドの場合、展開したライブラリを`lib/`に保持してください。実行可能ファイルを他の場所にデプロイする場合は、必要な共有ライブラリをデプロイし、ターゲットシステム上でローダーがそれらを検索できるように設定してください。
- **サンプルがフォントが見つからないと報告しています。** `fc-list : family | sort -u`を実行し、Times New RomanまたはDejaVu Serifがサンプルを実行しているアカウントに対して利用可能であることを確認してください。

## macOS への Aspose.PDF for C++ のインストール

macOS SDKをApple ClangおよびCMakeとともに使用して、1ページのPDFを生成するコマンドラインアプリケーションをビルドする。

### 1. ビルドツールのインストールとアーキテクチャの確認

Apple の手順に従って [Xcode コマンドラインツールのインストール](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) を実行し、次に macOS バージョンに対応した [CMake のダウンロードページ](https://cmake.org/download/) からインストーラを使用して CMake 3.18 以上をインストールしてください。

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

`arm64` を使用して Apple Silicon 用のネイティブビルドを行い、`x86_64` を使用して Intel 用のビルドを行います。Apple Silicon では、ネイティブのターミナルセッションでコマンドを実行して `arm64` 用にビルドしてください。SDK リリース用の [システム要件](/pdf/ja/cpp/system-requirements/) を確認してください。[バージョン 23.8 のリリースノート](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) では、Apple Silicon サポートの導入について説明しています。

サンプルでは Times New Roman を使用し、フォールバックとして Arial を使用します。Font Book を使用して、サンプルを実行するアカウントで、これらのフォントのいずれかを少なくとも 1 つ利用可能にしてください。

### 2. macOS SDK のダウンロードと展開

[Aspose.PDF for C++ のリリースページ](https://releases.aspose.com/pdf/cpp/) でバージョンを選択し、**macOS** とラベル付けされた ZIP アーカイブをダウンロードしてください。

プロジェクトディレクトリを作成します。アーカイブを展開し、その `include/` ディレクトリおよび `lib/` ディレクトリをプロジェクトディレクトリ内に配置し、それぞれの内容を保持してください。プロジェクトディレクトリから、共有ライブラリとサポートアーキテクチャを一覧表示します。

```sh
find lib -name '*.dylib' -exec file {} \;
```

ターゲットアーキテクチャに合わせたAspose.PDFおよびCodePorting共有ライブラリを特定してください。そのアーキテクチャを含むユニバーサルライブラリも使用可能です。同じSDKリリースからのヘッダーおよび両方のライブラリを保持してください。

### 3. サンプルプロジェクトの作成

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

`src/`ディレクトリを作成し、このファイルを`src/main.cpp`として保存してください。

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

### 4. ビルドおよびインストールの検証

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

CMake は実行可能ファイルを `dist/` に保存します。プロジェクトディレクトリから実行すると、そのディレクトリに `hello-world.pdf` が作成されます。PDF を開き、青い背景に黄色のテキストで「Hello, world!」が1ページ含まれていることを確認してください。ライセンスを適用し、評価制限を解除するには、[ライセンスの適用手順](/pdf/ja/cpp/licensing/) に従ってください。

### トラブルシューティング

- **リンカーが互換性のないアーキテクチャを報告する場合。** 各 dylib に対して `lipo -archs` を実行し、どちらにも CMake に指定したアーキテクチャが含まれることを確認してください。アーキテクチャを切り替えるときは、新しいビルドディレクトリを使用してください。
- **macOS が「Library not loaded.」と報告する場合。** `otool -L ./dist/aspose-pdf-example` を実行し、記録されている依存ライブラリのパスを確認してください。SDK ライブラリは設定済みの場所に置いてください。見つからないライブラリが間接的な依存関係の場合は、`otool -L` で依存ライブラリのパスを確認してください。
- **サンプルがフォントの不足を報告する場合。** Font Book を開き、Times New Roman または Arial がインストールされ、有効になっていることを確認してください。
