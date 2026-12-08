---
title: "Instalar a biblioteca C++"
linktitle: "Instalação"
type: docs
weight: 40
url: /pt/cpp/installation/
description: "Instalar ou atualizar o pacote Aspose.PDF.Cpp NuGet e preparar um projeto C++ para processamento PDF."
lastmod: "2026-12-08"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Instalar e referenciar o SDK nativo C++ PDF"
Abstract: "Adicionar Aspose.PDF for C++ a um projeto do Visual Studio por meio do NuGet ou utilizar uma distribuição do SDK baixada. Restaurar o pacote, configurar o projeto e verificar a instalação com um pequeno exemplo PDF."
---

# Instalar Aspose.PDF for C++ no Windows

Utilize o [Aspose.PDF.Pacote Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) nativo ao adicionar Aspose.PDF a um projeto C++.

## Instalar com NuGet

1. Abra seu projeto C++ no Visual Studio.
1. Selecione Ferramentas > Gerenciador de Pacotes NuGet > Console do Gerenciador de Pacotes.
1. Execute o seguinte comando:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Restaure os pacotes e compile o projeto.
1. Execute um pequeno exemplo de criação de documento para verificar a configuração.

Para selecionar uma versão específica, adicione a opção -Version seguida de uma versão de pacote disponível.

## Atualizar uma instalação existente

Execute o seguinte comando no Console do Gerenciador de Pacotes:

```powershell
Update-Package Aspose.PDF.Cpp
```

Recriar e verificar os fluxos de trabalho PDF do aplicativo após a atualização.

## Instalação a partir de uma distribuição

Baixe um SDK adequado em [Lançamentos da Aspose](https://releases.aspose.com/pdf/cpp/). Configure os caminhos de inclusão, os caminhos da biblioteca e a implantação em tempo de execução utilizando as instruções fornecidas com essa distribuição.

Revise [Requisitos do Sistema](/pdf/pt/cpp/system-requirements/) e [Licensing](/pdf/pt/cpp/licensing/) antes da implantação.

# Instalar Aspose.PDF for C++ no Linux

Instale o SDK Aspose.PDF for C++ ao lado do seu projeto, vincule suas bibliotecas compartilhadas com o CMake e gere um PDF para verificar a configuração. O exemplo abaixo destina-se ao Linux x86-64.

## 1. Instale as ferramentas de build e uma fonte

O exemplo utiliza o Clang com suporte a C++17 e o CMake 3.18 ou posterior. No Ubuntu ou Debian, instale as ferramentas de build e a fonte de fallback do exemplo:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Para este exemplo x86-64, o `uname -m` deve reportar o `x86_64`. Verifique os requisitos do sistema e as notas de lançamento da versão do SDK que você pretende utilizar, especialmente ao compilar em outra arquitetura. [Requisitos de sistema do Aspose.PDF for C++](https://docs.aspose.com/pdf/pt/cpp/system-requirements/)

Instale o pacote de fontes principais da Microsoft na máquina que executa o exemplo. No Ubuntu e Debian, o pacote é denominado `ttf-mscorefonts-installer`. Ele fornece Times New Roman, que este exemplo tenta primeiro, e Arial, que o exemplo da versão do fornecedor utiliza.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Este exemplo recorre ao DejaVu Serif quando o Times New Roman não está disponível.

## 2. Adicione o SDK do Linux ao seu projeto

Faça o download do arquivo ZIP do Aspose.PDF for C++ Linux para a versão escolhida. [Baixar Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

Crie um diretório de projeto e extraia as pastas `include/` e `lib/` do arquivo ZIP para dentro dele. Mantenha intacta a estrutura de diretórios interna de ambas as pastas.  ZXERAB0036XZ 3. Crie o projeto CMake e a amostra

## 3. Criar o projeto CMake e o exemplo

Salve este arquivo como `CMakeLists.txt` ao lado de `include/` e `lib/`. Caso sua versão do SDK utilize nomes de arquivos de biblioteca compartilhada diferentes, atualize os dois caminhos em `target_link_libraries` para corresponder aos arquivos em `lib/`.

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

Crie um diretório `src/` e salve este arquivo como `src/main.cpp`.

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

## 4. Compile e verifique a instalação

A partir do diretório do projeto, execute:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake coloca o executável de Lançamento em `dist/`. O programa grava `hello-world.pdf` no diretório de trabalho atual, que é o diretório do projeto neste exemplo. Abra o PDF e confirme que ele contém uma única página com “Hello, world!” em texto amarelo sobre um fundo azul. Uma marca d’água de avaliação é esperada quando o aplicativo é executado sem licença. [Baixar Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

## Solução de problemas

- **Um cabeçalho ou biblioteca está ausente durante a compilação.** Verifique a estrutura de diretórios extraída e compare os nomes dos arquivos com `target_include_directories` e `target_link_libraries` no arquivo CMake do projeto.
- **Uma biblioteca compartilhada está ausente em tempo de execução.** Execute `ldd ./dist/aspose-pdf-example` e verifique a presença de entradas não resolvidas. Para a compilação local, mantenha as bibliotecas extraídas em `lib/`. Se você implantar o executável em outro local, implante as bibliotecas compartilhadas necessárias e configure o carregador para encontrá-las no sistema de destino.
- **A amostra relata uma fonte ausente.** Execute `fc-list : family | sort -u` e verifique se a fonte Times New Roman ou DejaVu Serif está disponível para a conta que executa a amostra.

# Instalar Aspose.PDF for C++ no macOS

Use o SDK do macOS com o Apple Clang e o CMake para compilar um aplicativo de linha de comando que gera uma página única de PDF.

## 1. Instale as ferramentas de build e verifique sua arquitetura

Instale as Ferramentas de linha de comando do Xcode e o CMake 3.18 ou posterior. [Ferramentas de linha de comando da Apple](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [downloads do CMake](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Utilize `arm64` para uma compilação nativa Apple Silicon ou `x86_64` para uma compilação Intel. Em Apple Silicon, execute os comandos em uma sessão nativa do Terminal para compilar para `arm64`. Verifique os requisitos da sua versão do SDK. [Requisitos de sistema do Aspose.PDF for C++](https://docs.aspose.com/pdf/pt/cpp/system-requirements/) · [Suporte do Aspose ao Apple Silicon](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

A amostra utiliza Times New Roman e recorre ao Arial como alternativa. Utilize o Font Book para disponibilizar pelo menos uma dessas fontes para a conta que executa a amostra.

## 2. Baixe e extraia o SDK do macOS

Baixe o arquivo ZIP rotulado como **macOS** para a versão escolhida. [Baixar Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

Crie um diretório de projeto. Extraia o arquivo e coloque seus diretórios `include/` e `lib/` no diretório do projeto, preservando seu conteúdo. A partir do diretório do projeto, liste as bibliotecas compartilhadas e suas arquiteturas suportadas:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifique as bibliotecas compartilhadas Aspose.PDF e CodePorting para sua arquitetura de destino. Bibliotecas universais também podem ser utilizadas se incluírem essa arquitetura. Mantenha os cabeçalhos e ambas as bibliotecas da mesma versão do SDK.

## 3. Crie o projeto de exemplo

Salve este arquivo como `CMakeLists.txt` ao lado de `include/` e `lib/`.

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

Crie um diretório `src/` e salve este arquivo como `src/main.cpp`.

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

## 4. Compile e verifique a instalação

A partir do diretório do projeto, substitua os dois caminhos reservados pelos arquivos reais que você identificou sob `lib/`. Defina `CMAKE_OSX_ARCHITECTURES` como `x86_64` para uma compilação Intel.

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

O executável é colocado em `dist/` e escreve `hello-world.pdf` no diretório de trabalho atual. Confirme que o PDF contém uma página com o texto "Hello, world!" em amarelo sobre um fundo azul. O SDK opera em modo de avaliação até que você aplique uma licença. [Baixar Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/)

## Solução de problemas

- **O vinculador relata uma arquitetura incompatível.** Utilize `lipo -archs` em cada dylib e verifique que ambos contêm a arquitetura passada ao CMake. Utilize um diretório de compilação novo ao alternar arquiteturas.
- **macOS exibe a mensagem "Library not loaded."** Execute `otool -L ./dist/aspose-pdf-example` para inspecionar os caminhos de dependência gravados. Mantenha as bibliotecas do SDK em seus locais configurados e inspecione os caminhos de dependência delas com `otool -L` caso a biblioteca ausente seja uma dependência indireta.
- **O exemplo relata uma fonte ausente.** Abra o Font Book e verifique se a Times New Roman ou a Arial está instalada e ativada.
