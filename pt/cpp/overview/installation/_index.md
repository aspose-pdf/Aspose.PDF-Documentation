---
title: "Instalar a biblioteca C++"
linktitle: "Instalação"
type: docs
weight: 40
url: /pt/cpp/installation/
description: "Instalar ou atualizar o pacote Aspose.PDF.Cpp NuGet e preparar um projeto C++ para processamento PDF."
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: "Instalar e referenciar o SDK nativo C++ PDF"
Abstract: "Adicionar Aspose.PDF for C++ a um projeto do Visual Studio por meio do NuGet ou utilizar uma distribuição do SDK baixada. Restaurar o pacote, configurar o projeto e verificar a instalação com um pequeno exemplo PDF."
---

## Instalar Aspose.PDF for C++ no Windows

Utilize o [pacote Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) nativo ao adicionar Aspose.PDF a um projeto C++.

### Instalar com NuGet

1. Abra seu projeto C++ no Visual Studio.
1. Selecione **Tools > NuGet Package Manager > Package Manager Console**.
1. Execute o seguinte comando:

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. Restaure os pacotes e compile o projeto.
1. Execute um pequeno exemplo de criação de documento para verificar a configuração.

Para selecionar uma versão específica, adicione a opção `-Version` com uma versão de pacote disponível.

### Atualizar uma instalação existente

Execute o seguinte comando no Console do Gerenciador de Pacotes:

```powershell
Update-Package Aspose.PDF.Cpp
```

Recriar e verificar os fluxos de trabalho PDF do aplicativo após a atualização.

### Instalação a partir de uma distribuição

Baixe um SDK adequado em [Lançamentos da Aspose](https://releases.aspose.com/pdf/cpp/). Configure os caminhos de inclusão, os caminhos da biblioteca e a implantação em tempo de execução utilizando as instruções fornecidas com essa distribuição.

Revise [Requisitos do Sistema](/pdf/pt/cpp/system-requirements/) e [Licenciamento](/pdf/pt/cpp/licensing/) antes da implantação.

## Instalar Aspose.PDF for C++ no Linux

O arquivo ZIP do SDK Linux inclui cabeçalhos, bibliotecas compartilhadas, um projeto de exemplo e documentos de licença. Por exemplo, `Aspose.PDF.Cpp.26.11.Linux.zip` tem a seguinte estrutura (os arquivos de cabeçalho e os arquivos de compilação gerados são abreviados):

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

- **`ReadMe.txt`** descreve o suporte a Clang da versão, o mínimo CMake 3.18 e a configuração de fontes para o exemplo incluído.
- **`include/Aspose.PDF.Cpp/`** contém os cabeçalhos da API PDF. **`include/asposecpplib/`** contém os cabeçalhos de suporte do framework C++. Adicione tanto `include/` quanto `include/asposecpplib/` aos caminhos de inclusão do seu projeto, como mostrado no exemplo CMake abaixo.
- **`lib/`** contém as bibliotecas compartilhadas Aspose.PDF e CodePorting para Linux x86-64. Vincule ambas as bibliotecas e torne-as disponíveis ao carregador de tempo de execução. Mantenha os cabeçalhos e as bibliotecas da mesma versão juntos.
- **`example/`** contém um projeto CMake e código-fonte que criam `helloworld.pdf` e `helloworld.docx`. O arquivo também inclui um executável, documentos gerados e artefatos de compilação CMake em `example/build/`. Reconstrua o exemplo para o seu ambiente em vez de reutilizar sua configuração CMake em cache. O script `build_clang.sh` incluído exclui e recria `build/` relativo ao diretório atual, portanto execute‑o a partir de `example/` somente após preservar quaisquer arquivos que você precise lá.
- **`license/`** contém o contrato de licença de usuário final e avisos de terceiros. Esses documentos não ativam uma licença comprada; consulte [Licenciamento](/pdf/pt/cpp/licensing/) para instruções de ativação.

As instruções abaixo visam Linux x86-64 e usam um exemplo separado que cria `hello-world.pdf`. Extraia os diretórios `include/` e `lib/` do arquivo ao lado do seu projeto, preservando sua estrutura interna, e então siga as etapas de configuração do Ubuntu e as etapas compartilhadas do CMake abaixo.

### Instalar no Ubuntu 18.04

No Ubuntu 18.04 (Bionic Beaver), prepare um ambiente x86-64 antes de continuar com o exemplo Linux. Escolha uma versão do SDK cujos requisitos suportem esta distribuição; esses comandos não estabelecem compatibilidade com todas as versões do SDK.

Instale o Clang 6 e a fonte de reserva do exemplo:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

O Ubuntu 18.04 fornece [Clang 6 por padrão](https://ubuntu.com/developers/docs/reference/availability/llvm/). Se a sua versão do SDK requer um compilador mais recente, instale esse compilador suportado e use seu nome executável abaixo.

O pacote CMake 3.10 da distribuição é mais antigo que o mínimo 3.18 usado neste guia. Instale o CMake 3.18 ou posterior a partir dos [downloads oficiais do CMake](https://cmake.org/download/), selecionando uma versão e método de instalação compatíveis com o Ubuntu 18.04. Certifique-se de que a instalação esteja no seu `PATH`, então verifique a versão:

```sh
cmake --version
```

Continue com as etapas 2 e 3 abaixo para extrair o SDK Linux e criar `CMakeLists.txt` e `src/main.cpp`. DejaVu Serif é suficiente para a fonte de reserva do exemplo; a instalação das fontes principais da Microsoft é opcional.

Para a etapa 4, use um diretório de compilação separado e selecione o compilador instalado explicitamente:

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Verifique se nenhuma biblioteca aparece na saída de `ldd` como `not found`, então abra `hello-world.pdf` e verifique a saída descrita na etapa 4. Se uma biblioteca exigir uma versão mais nova do GLIBC ou GLIBCXX, use um SDK compatível com o Ubuntu 18.04 ou mude para um sistema operacional suportado por esse SDK.

### Instalar no Ubuntu 26.04

No Ubuntu 26.04 LTS, instale as ferramentas de compilação e a fonte de fallback da amostra:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Para este exemplo, `uname -m` deve relatar `x86_64`. O projeto requer suporte a C++17 e CMake 3.18 ou posterior. O Ubuntu 26.04 fornece [Clang 21 por padrão](https://ubuntu.com/developers/docs/reference/availability/llvm/). Verifique os [requisitos e notas de versão da sua versão do SDK](https://releases.aspose.com/pdf/cpp/) antes de selecionar um compilador; a disponibilidade dessas ferramentas não confirma, por si só, o suporte do SDK ao Ubuntu 26.04.

A amostra tenta Times New Roman e recorre a DejaVu Serif, que está instalada acima. Opcionalmente, instale as fontes principais da Microsoft:

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Conclua as etapas 2 e 3 na configuração compartilhada abaixo, então compile e execute a amostra com um diretório de compilação separado:

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Verifique se nenhuma biblioteca aparece na saída de `ldd` como `not found`. Abra `hello-world.pdf` e verifique a saída descrita no passo 4 abaixo.

### Configuração comum do projeto Linux

Depois de instalar as ferramentas para a sua versão do Ubuntu (passo 1), use o layout de SDK e o exemplo a seguir para qualquer distribuição. Mantenha os cabeçalhos e as bibliotecas compartilhadas da mesma versão do SDK.

#### 2. Adicionar o SDK do Linux ao projeto

Na [página de versões do Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), selecione sua versão e baixe seu arquivo ZIP para Linux.

Crie um diretório de projeto e extraia as pastas `include/` e `lib/` do arquivo ZIP para dentro dele. Mantenha intacta a estrutura de diretórios interna de ambas as pastas.  ZXERAB0036XZ 3. Crie o projeto CMake e a amostra

#### 3. Criar o projeto CMake e o exemplo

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

#### 4. Compilar e verificar a instalação

A partir do diretório do projeto, execute:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

O CMake salva o executável Release em `dist/`. Quando você o executa a partir do diretório do projeto, ele cria `hello-world.pdf` nesse diretório. Abra o PDF e confirme que ele contém uma página com “Hello, world!” em texto amarelo sobre fundo azul. Uma marca d'água de avaliação aparece a menos que você aplique uma licença; veja [Licenciamento](/pdf/pt/cpp/licensing/) para detalhes.

#### Solução de problemas

- **Um cabeçalho ou biblioteca está ausente durante a compilação.** Verifique a estrutura de diretórios extraída e compare os nomes dos arquivos com `target_include_directories` e `target_link_libraries` no arquivo CMake do projeto.
- **Uma biblioteca compartilhada está ausente em tempo de execução.** Execute `ldd ./dist/aspose-pdf-example` e verifique a presença de entradas não resolvidas. Para a compilação local, mantenha as bibliotecas extraídas em `lib/`. Se você implantar o executável em outro local, implante as bibliotecas compartilhadas necessárias e configure o carregador para encontrá-las no sistema de destino.
- **A amostra relata uma fonte ausente.** Execute `fc-list : family | sort -u` e verifique se a fonte Times New Roman ou DejaVu Serif está disponível para a conta que executa a amostra.

## Instalar Aspose.PDF for C++ no macOS

Use o SDK do macOS com o Apple Clang e o CMake para compilar um aplicativo de linha de comando que gera uma página única de PDF.

### 1. Instalar as ferramentas de compilação e verificar a arquitetura

Siga as instruções da Apple para [instalar as Ferramentas de Linha de Comando do Xcode](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/), e então instale o CMake 3.18 ou superior usando um instalador da [página de downloads do CMake](https://cmake.org/download/) que suporte sua versão do macOS.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Use `arm64` para uma compilação nativa Apple Silicon ou `x86_64` para uma compilação Intel. No Apple Silicon, execute os comandos em uma sessão nativa do Terminal para compilar para `arm64`. Revise o [requisitos do sistema](/pdf/pt/cpp/system-requirements/) para a sua versão do SDK. As [notas de lançamento da versão 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) descrevem a introdução do suporte ao Apple Silicon.

A amostra utiliza Times New Roman e recorre ao Arial como alternativa. Utilize o Font Book para disponibilizar pelo menos uma dessas fontes para a conta que executa a amostra.

### 2. Baixar e extrair o SDK do macOS

Na [página de versões do Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), selecione sua versão e baixe o arquivo ZIP rotulado **macOS**.

Crie um diretório de projeto. Extraia o arquivo e coloque seus diretórios `include/` e `lib/` no diretório do projeto, preservando seu conteúdo. A partir do diretório do projeto, liste as bibliotecas compartilhadas e suas arquiteturas suportadas:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifique as bibliotecas compartilhadas Aspose.PDF e CodePorting para sua arquitetura de destino. Bibliotecas universais também podem ser utilizadas se incluírem essa arquitetura. Mantenha os cabeçalhos e ambas as bibliotecas da mesma versão do SDK.

### 3. Criar o projeto de exemplo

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

### 4. Compilar e verificar a instalação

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

O CMake salva o executável em `dist/`. Quando você o executa a partir do diretório do projeto, ele cria `hello-world.pdf` nesse diretório. Abra o PDF e confirme que ele contém uma página com “Hello, world!” em texto amarelo sobre fundo azul. Siga as [instruções de licenciamento](/pdf/pt/cpp/licensing/) para aplicar uma licença e remover as restrições de avaliação.

### Solução de problemas

- **O vinculador relata uma arquitetura incompatível.** Utilize `lipo -archs` em cada dylib e verifique que ambos contêm a arquitetura passada ao CMake. Utilize um diretório de compilação novo ao alternar arquiteturas.
- **macOS exibe a mensagem "Library not loaded."** Execute `otool -L ./dist/aspose-pdf-example` para inspecionar os caminhos de dependência gravados. Mantenha as bibliotecas do SDK em seus locais configurados e inspecione os caminhos de dependência delas com `otool -L` caso a biblioteca ausente seja uma dependência indireta.
- **O exemplo relata uma fonte ausente.** Abra o Font Book e verifique se a Times New Roman ou a Arial está instalada e ativada.
