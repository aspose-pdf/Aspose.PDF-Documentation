---
title: Instalar la biblioteca C++
linktitle: Instalación
type: docs
weight: 40
url: /es/cpp/installation/
description: Instale o actualice el paquete Aspose.PDF.Cpp NuGet y prepare un proyecto en C++ para el procesamiento de PDF.
lastmod: "2026-12-16"
sitemap:
    changefreq: "monthly"
    priority: 0.7
TechArticle: true
AlternativeHeadline: Instale y haga referencia al SDK nativo C++ PDF
Abstract: Agregue Aspose.PDF for C++ a un proyecto de Visual Studio mediante NuGet o utilice una distribución del SDK descargada. Restaure el paquete, configure el proyecto y verifique la configuración con un pequeño ejemplo en PDF.
---

## Instalar Aspose.PDF for C++ en Windows

Utilice el paquete nativo [Aspose.PDF.Cpp](https://www.nuget.org/packages/Aspose.PDF.Cpp/) al agregar Aspose.PDF a un proyecto C++.

### Instalar con NuGet

1. Abra su proyecto C++ en Visual Studio.
1. Seleccione **Herramientas > NuGet Package Manager > Consola del Administrador de paquetes**.
1. Ejecute el siguiente comando:

   ```powershell
   Install-Package Aspose.PDF.Cpp
   ```

1. Restaure los paquetes y compile el proyecto.
1. Ejecute un pequeño ejemplo de creación de documentos para verificar la configuración.

Para seleccionar una versión específica, añada la opción `-Version` con una versión de paquete disponible.

### Actualizar una instalación existente

Ejecute el siguiente comando en la Consola del Administrador de paquetes:

```powershell
Update-Package Aspose.PDF.Cpp
```

Reconstruye y verifica los flujos de trabajo en PDF de la aplicación tras la actualización.

### Instalar desde una distribución

Descargue un SDK adecuado desde [versiones de Aspose](https://releases.aspose.com/pdf/cpp/). Configure las rutas de inclusión, las rutas de biblioteca y el despliegue en tiempo de ejecución utilizando las instrucciones proporcionadas con esa distribución.

Revise [Requisitos del sistema](/pdf/es/cpp/system-requirements/) y [Licencias](/pdf/es/cpp/licensing/) antes del despliegue.

## Instalar Aspose.PDF for C++ en Linux

El archivo ZIP del SDK de Linux incluye encabezados, bibliotecas compartidas, un proyecto de muestra y documentos de licencia. Por ejemplo, `Aspose.PDF.Cpp.26.11.Linux.zip` tiene el siguiente diseño (los archivos de encabezado y los archivos de compilación generados están abreviados):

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

- **`ReadMe.txt`** describe el soporte de Clang de la versión, el mínimo CMake 3.18 y la configuración de fuentes para la muestra incluida.
- **`include/Aspose.PDF.Cpp/`** contiene los encabezados de la API PDF. **`include/asposecpplib/`** contiene los encabezados del framework C++ de soporte. Añada tanto `include/` como `include/asposecpplib/` a las rutas de inclusión de su proyecto, como se muestra en el ejemplo de CMake a continuación.
- **`lib/`** contiene las bibliotecas compartidas Aspose.PDF y CodePorting para Linux x86-64. Vincule ambas bibliotecas y hágalas disponibles para el cargador en tiempo de ejecución. Mantenga los encabezados y las bibliotecas de la misma versión juntos.
- **`example/`** contiene un proyecto CMake y código fuente que crean `helloworld.pdf` y `helloworld.docx`. El archivo también incluye un ejecutable, documentos generados y artefactos de compilación de CMake en `example/build/`. Reconstruya el ejemplo para su entorno en lugar de reutilizar su configuración CMake en caché. El script `build_clang.sh` incluido elimina y recrea `build/` relativo al directorio actual, por lo que debe ejecutarlo desde `example/` solo después de preservar los archivos que necesite allí.
- **`license/`** contiene el acuerdo de licencia de usuario final y los avisos de terceros. Estos documentos no activan una licencia comprada; consulte [Licencias](/pdf/es/cpp/licensing/) para obtener instrucciones de activación.

Las instrucciones a continuación están dirigidas a Linux x86-64 y utilizan un ejemplo separado que crea `hello-world.pdf`. Extraiga los directorios `include/` y `lib/` del archivo, junto a su proyecto, preservando su estructura interna, y luego siga la configuración de Ubuntu y los pasos compartidos de CMake a continuación.

### Instalar en Ubuntu 18.04

En Ubuntu 18.04 (Bionic Beaver), prepare un entorno x86-64 antes de continuar con el ejemplo de Linux. Elija una versión del SDK cuyas requisitos sean compatibles con esta distribución; estos comandos no garantizan la compatibilidad con todas las versiones del SDK.

Instale Clang 6 y la fuente de respaldo del ejemplo:

```sh
sudo apt update
sudo apt install build-essential clang-6.0 unzip fontconfig fonts-dejavu-core
uname -m
clang++-6.0 --version
```

Ubuntu 18.04 proporciona [Clang 6 por defecto](https://ubuntu.com/developers/docs/reference/availability/llvm/). Si la versión de su SDK requiere un compilador más reciente, instale ese compilador compatible y use su nombre ejecutable a continuación.

El paquete CMake 3.10 de la distribución es más antiguo que el mínimo 3.18 utilizado por esta guía. Instale CMake 3.18 o posterior desde los [descargas oficiales de CMake](https://cmake.org/download/), seleccionando una versión y método de instalación compatibles con Ubuntu 18.04. Asegúrese de que la instalación esté en su `PATH`, luego compruebe la versión:

```sh
cmake --version
```

Continúe con los pasos 2 y 3 a continuación para extraer el SDK de Linux y crear `CMakeLists.txt` y `src/main.cpp`. DejaVu Serif es suficiente como fuente de respaldo del ejemplo; la instalación de las fuentes principales de Microsoft es opcional.

Para el paso 4, use un directorio de compilación separado y seleccione explícitamente el compilador instalado:

```sh
cmake -S . -B build/ubuntu1804 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++-6.0
cmake --build build/ubuntu1804 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Verifique que `ldd` informe que no hay bibliotecas como `not found`, luego abra `hello-world.pdf` y verifique la salida descrita en el paso 4. Si una biblioteca requiere una versión más nueva de GLIBC o GLIBCXX, use un SDK compatible con Ubuntu 18.04 o cambie a un sistema operativo compatible con ese SDK.

### Instalar en Ubuntu 26.04

En Ubuntu 26.04 LTS, instale las herramientas de compilación y la fuente de reserva del ejemplo:

```sh
sudo apt update
sudo apt install build-essential clang cmake unzip fontconfig fonts-dejavu-core
uname -m
clang++ --version
cmake --version
```

Para este ejemplo, `uname -m` debe informar `x86_64`. El proyecto requiere soporte C++17 y CMake 3.18 o posterior. Ubuntu 26.04 proporciona [Clang 21 por defecto](https://ubuntu.com/developers/docs/reference/availability/llvm/). Verifique los [requisitos y notas de la versión para su versión del SDK](https://releases.aspose.com/pdf/cpp/) antes de seleccionar un compilador; la disponibilidad de estas herramientas no confirma por sí sola el soporte del SDK para Ubuntu 26.04.

El ejemplo prueba Times New Roman y recurre a DejaVu Serif, que está instalado arriba. Opcionalmente, instale las fuentes principales de Microsoft:

```sh
sudo apt install ttf-mscorefonts-installer
sudo fc-cache -f -v
```

Complete los pasos 2 y 3 en la configuración compartida a continuación, luego compile y ejecute el ejemplo con un directorio de compilación separado:

```sh
cmake -S . -B build/ubuntu2604 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/ubuntu2604 --config Release
ldd ./dist/aspose-pdf-example
./dist/aspose-pdf-example
test -s hello-world.pdf
```

Compruebe que `ldd` no informe bibliotecas como `not found`. Abra `hello-world.pdf` y verifique la salida descrita en el paso 4 a continuación.

### Configuración común del proyecto en Linux

Después de instalar las herramientas para su versión de Ubuntu (paso 1), utilice el siguiente diseño de SDK y ejemplo para cualquiera de las distribuciones. Mantenga los encabezados y las bibliotecas compartidas de la misma versión del SDK.

#### 2. Añadir el SDK de Linux al proyecto

En la [página de versiones de Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), seleccione su versión y descargue su archivo ZIP para Linux.

Cree un directorio de proyecto y extraiga las carpetas `include/` y `lib/` del archivo ZIP en él. Mantenga la estructura de directorios dentro de ambas carpetas intacta.

#### 3. Crear el proyecto CMake y el ejemplo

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

#### 4. Compilar y verificar la instalación

Desde el directorio del proyecto, ejecuta:

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++
cmake --build build/release --config Release
./dist/aspose-pdf-example
test -s hello-world.pdf
```

CMake guarda el ejecutable Release en `dist/`. Cuando lo ejecuta desde el directorio del proyecto, crea `hello-world.pdf` en ese directorio. Abra el PDF y confirme que contiene una página con “Hello, world!” en texto amarillo sobre fondo azul. Aparece una marca de agua de evaluación a menos que aplique una licencia; vea [Licencias](/pdf/es/cpp/licensing/) para más detalles.

#### Resolución de problemas

- **Falta un encabezado o una biblioteca durante la compilación.** Verifique la estructura de directorios extraída y compare los nombres de archivo con `target_include_directories` y `target_link_libraries` en el archivo CMake del proyecto.
- **Falta una biblioteca compartida en tiempo de ejecución.** Ejecuta `ldd ./dist/aspose-pdf-example` y verifica las entradas no resueltas. Para la compilación local, conserva las bibliotecas extraídas en `lib/`. Si despliegas el ejecutable en otro lugar, despliega las bibliotecas compartidas necesarias y configura el cargador para que las encuentre en el sistema de destino.
- **La muestra informa que falta una fuente.** Ejecute `fc-list : family | sort -u` y verifique que Times New Roman o DejaVu Serif estén disponibles para la cuenta que ejecuta la muestra.

## Instalar Aspose.PDF for C++ en macOS

Utiliza el SDK de macOS con Apple Clang y CMake para crear una aplicación de línea de comandos que genere una PDF de una página.

### 1. Instalar las herramientas de compilación y comprobar la arquitectura

Siga las instrucciones de Apple para [instalar las Herramientas de Línea de Comando de Xcode](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/), y luego instale CMake 3.18 o posterior usando un instalador de la [página de descargas de CMake](https://cmake.org/download/) que sea compatible con su versión de macOS.

```sh
xcode-select --install
clang++ --version
cmake --version
uname -m
```

Utilice `arm64` para una compilación nativa de Apple Silicon o `x86_64` para una compilación Intel. En Apple Silicon, ejecute los comandos en una sesión de Terminal nativa para compilar para `arm64`. Revise los [requisitos del sistema](/pdf/es/cpp/system-requirements/) de su versión del SDK. Las [notas de la versión 23.8](https://releases.aspose.com/pdf/cpp/release-notes/2023/aspose-pdf-for-cpp-23-8-release-notes/) describen la introducción del soporte para Apple Silicon.

El ejemplo usa Times New Roman y recurre a Arial. Use Font Book para que al menos una de estas fuentes esté disponible para la cuenta que ejecuta el ejemplo.

### 2. Descargar y extraer el SDK de macOS

En la [página de versiones de Aspose.PDF for C++](https://releases.aspose.com/pdf/cpp/), seleccione su versión y descargue el archivo ZIP etiquetado **macOS**.

Crear un directorio de proyecto. Extraiga el archivo y coloque sus directorios `include/` y `lib/` en el directorio del proyecto, preservando su contenido. Desde el directorio del proyecto, enumere las bibliotecas compartidas y sus arquitecturas compatibles:

```sh
find lib -name '*.dylib' -exec file {} \;
```

Identifique la Aspose.PDF y las bibliotecas compartidas de CodePorting para su arquitectura objetivo. También se pueden usar bibliotecas universales si incluyen esa arquitectura. Mantenga los encabezados y ambas bibliotecas de la misma versión del SDK.

### 3. Crear el proyecto de ejemplo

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

### 4. Compilar y verificar la instalación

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

CMake guarda el ejecutable en `dist/`. Cuando lo ejecuta desde el directorio del proyecto, crea `hello-world.pdf` en ese directorio. Abra el PDF y confirme que contiene una página con “Hello, world!” en texto amarillo sobre un fondo azul. Siga las [instrucciones de licencia](/pdf/es/cpp/licensing/) para aplicar una licencia y eliminar las restricciones de evaluación.

### Resolución de problemas

- **El enlazador informa una arquitectura incompatible.** Use `lipo -archs` en cada dylib y verifique que ambos contengan la arquitectura pasada a CMake. Use un directorio de compilación limpio al cambiar de arquitecturas.
- **macOS informa “Library not loaded.”** Ejecute `otool -L ./dist/aspose-pdf-example` para inspeccionar las rutas de dependencia registradas. Mantenga las bibliotecas del SDK en sus ubicaciones configuradas e inspeccione sus rutas de dependencia con `otool -L` si la biblioteca faltante es una dependencia indirecta.
- **La muestra informa una fuente faltante.** Abra Font Book y verifique que Times New Roman o Arial estén instalados y habilitados.
