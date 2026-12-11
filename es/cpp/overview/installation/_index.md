---
title: Instalar la biblioteca C++
linktitle: Instalación
type: docs
weight: 40
url: /es/cpp/installation/
description: Instale o actualice el paquete Aspose.PDF.Cpp NuGet y prepare un proyecto en C++ para el procesamiento de PDF.
lastmod: "2026-12-07"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Instale y haga referencia al SDK nativo C++ PDF
Abstract: Agregue Aspose.PDF for C++ a un proyecto de Visual Studio mediante NuGet o utilice una distribución del SDK descargada. Restaure el paquete, configure el proyecto y verifique la configuración con un pequeño ejemplo en PDF.
---

# Instalar Aspose.PDF for C++ en Windows

Utilice el paquete nativo [Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) al agregar Aspose.PDF a un proyecto C++.

## Instalar con NuGet

1. Abra tu proyecto C++ en Visual Studio.
1. Seleccione Herramientas > Administrador de paquetes NuGet > Consola del Administrador de paquetes.
1. Ejecute el siguiente comando:

```powershell
Install-Package Aspose.PDF.Cpp
```

1. Restaurar paquetes y compilar el proyecto.
1. Ejecute un pequeño ejemplo de creación de documentos para verificar la configuración.

Para seleccionar una versión específica, añada la opción -Version con una versión de paquete disponible.

## Actualizar una instalación existente

Ejecute el siguiente comando en la Consola del Administrador de paquetes:

```powershell
Update-Package Aspose.PDF.Cpp
```

Reconstruye y verifica los flujos de trabajo en PDF de la aplicación tras la actualización.

## Instalar desde una distribución

Descargue un SDK adecuado desde [Aspose releases](https://releases.aspose.com/pdf/cpp/). Configure las rutas de inclusión, las rutas de biblioteca y el despliegue en tiempo de ejecución utilizando las instrucciones proporcionadas con esa distribución.

Revise [System Requirements](/pdf/es/cpp/system-requirements/) y [Licensing](/pdf/es/cpp/licensing/) antes del despliegue.

# Instalar Aspose.PDF for C++ en Linux

Instale el SDK de Aspose.PDF for C++ junto a su proyecto, vincule sus bibliotecas compartidas con CMake y genere un PDF para verificar la configuración. El ejemplo a continuación está dirigido a Linux x86-64.

## 1. Instala las herramientas de compilación y una fuente

El ejemplo usa Clang con soporte para C++17 y CMake 3.18 o posterior. En Ubuntu o Debian, instala las herramientas de compilación y la fuente de respaldo de la muestra:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Para este ejemplo en x86-64, `uname -m` debería reportar `x86_64`. Verifique los requisitos del sistema y las notas de la versión del SDK que planea usar, especialmente al compilar para otra arquitectura. [Aspose.PDF para los requisitos del sistema C++](https://docs.aspose.com/pdf/es/cpp/system-requirements/)

Instale el paquete de fuentes principales de Microsoft en la máquina que ejecuta el ejemplo. En Ubuntu y Debian, el paquete se llama `ttf-mscorefonts-installer`. Proporciona Times New Roman, que este ejemplo prueba primero, y Arial, que utiliza el ejemplo de lanzamiento del proveedor.

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Esta muestra recurre a DejaVu Serif cuando Times New Roman no está disponible.

## 2. Añade el SDK de Linux a tu proyecto

Descargue el archivo ZIP de Linux C++ de Aspose.PDF para la versión elegida. [Aspose.PDF para descargas de C++](https://releases.aspose.com/pdf/cpp/)

Cree un directorio de proyecto y extraiga las carpetas `include/` y `lib/` del archivo ZIP en él. Mantenga la estructura de directorios dentro de ambas carpetas intacta.

## 3. Crear el proyecto CMake y el ejemplo

Guarda este archivo como `CMakeLists.txt` junto a `include/` y `lib/`. Si tu versión del SDK usa nombres de bibliotecas compartidas diferentes, actualiza ambas rutas en `target_link_libraries` para que coincidan con los nombres de los archivos en `lib/`.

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

Crea un directorio llamado `src/` y guarda este archivo como `src/main.cpp`.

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

## 4. Compilar y verificar la instalación

Desde el directorio del proyecto, ejecuta:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake coloca el ejecutable de Release en `dist/`. El programa escribe `hello-world.pdf` en el directorio de trabajo actual, que es el directorio del proyecto en este ejemplo. Abra el PDF y confirme que contiene una sola página con “Hello, world!” en texto amarillo sobre un fondo azul. Se espera una marca de agua de evaluación cuando la aplicación se ejecute sin una licencia. [Aspose.PDF para descargas de C++](https://releases.aspose.com/pdf/cpp/)

## Resolución de problemas

- **Falta un encabezado o una biblioteca durante la compilación.** Verifique la estructura de directorios extraída y compare los nombres de archivo con `target_include_directories` y `target_link_libraries` en el archivo CMake del proyecto.
- **Falta una biblioteca compartida en tiempo de ejecución.** Ejecuta `ldd ./dist/aspose-pdf-example` y verifica las entradas no resueltas. Para la compilación local, conserva las bibliotecas extraídas en `lib/`. Si despliegas el ejecutable en otro lugar, despliega las bibliotecas compartidas necesarias y configura el cargador para que las encuentre en el sistema de destino.
- **La muestra informa que falta una fuente.** Ejecute `fc-list : family | sort -u` y verifique que Times New Roman o DejaVu Serif estén disponibles para la cuenta que ejecuta la muestra.

# Instalar Aspose.PDF for C++ en macOS

Utiliza el SDK de macOS con Apple Clang y CMake para crear una aplicación de línea de comandos que genere una PDF de una página.

## 1. Instala las herramientas de compilación y verifica tu arquitectura

Instala las Herramientas de Línea de Comandos de Xcode y CMake 3.18 o posterior. [Apple Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) · [CMake downloads](https://cmake.org/download/)

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Utilice `arm64` para una compilación nativa de Apple Silicon o `x86_64` para una compilación Intel. En Apple Silicon, ejecute los comandos en una sesión de Terminal nativa para compilar para `arm64`. Verifique los requisitos para su versión del SDK. [Aspose.PDF para los requisitos del sistema C++](https://docs.aspose.com/pdf/es/cpp/system-requirements/) · [Soporte Apple Silicon de Aspose](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/)

El ejemplo usa Times New Roman y recurre a Arial. Use Font Book para que al menos una de estas fuentes esté disponible para la cuenta que ejecuta el ejemplo.

## 2. Descargar y extraer el SDK de macOS

Descargue el archivo ZIP etiquetado **macOS** para su versión elegida. [Aspose.PDF para descargas de C++](https://releases.aspose.com/pdf/cpp/)

Crear un directorio de proyecto. Extraiga el archivo y coloque sus directorios `include/` y `lib/` en el directorio del proyecto, preservando su contenido. Desde el directorio del proyecto, enumere las bibliotecas compartidas y sus arquitecturas compatibles:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifique la Aspose.PDF y las bibliotecas compartidas de CodePorting para su arquitectura objetivo. También se pueden usar bibliotecas universales si incluyen esa arquitectura. Mantenga los encabezados y ambas bibliotecas de la misma versión del SDK.

## 3. Crear el proyecto de ejemplo

Guarda este archivo como `CMakeLists.txt` junto a `include/` y `lib/`.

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

Crea un directorio `src/` y guarda este archivo como `src/main.cpp`.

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

## 4. Compilar y verificar la instalación

Desde el directorio del proyecto, reemplace las dos rutas de marcador de posición con los archivos reales que identificó bajo `lib/`. Establezca `CMAKE_OSX_ARCHITECTURES` a `x86_64` para una compilación Intel.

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

El ejecutable se coloca en `dist/` y escribe `hello-world.pdf` en el directorio de trabajo actual. Confirme que el PDF contiene una página con “Hello, world!” en texto amarillo sobre un fondo azul. El SDK se ejecuta en modo de evaluación hasta que aplique una licencia. [Aspose.PDF para descargas de C++](https://releases.aspose.com/pdf/cpp/)

## Resolución de problemas

- **El enlazador informa una arquitectura incompatible.** Use `lipo -archs` en cada dylib y verifique que ambos contengan la arquitectura pasada a CMake. Use un directorio de compilación limpio al cambiar de arquitecturas.
- **macOS informa “Library not loaded.”** Ejecute `otool -L ./dist/aspose-pdf-example` para inspeccionar las rutas de dependencia registradas. Mantenga las bibliotecas del SDK en sus ubicaciones configuradas e inspeccione sus rutas de dependencia con `otool -L` si la biblioteca faltante es una dependencia indirecta.
- **La muestra informa una fuente faltante.** Abra Font Book y verifique que Times New Roman o Arial estén instalados y habilitados.
